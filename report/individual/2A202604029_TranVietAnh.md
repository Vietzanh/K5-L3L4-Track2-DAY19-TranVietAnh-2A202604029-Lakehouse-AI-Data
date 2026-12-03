# Báo cáo cá nhân — Lab 19: Lakehouse và quản lý dữ liệu AI có phiên bản

## 1. Thông tin

- Họ và tên: Trần Việt Anh
- MSSV: 2A202604029
- Lớp: AI20K — K5 · L3/L4 · Track2
- Repo bài nộp: https://github.com/Vietzanh/K5-L3L4-Track2-DAY19-TranVietAnh-2A202604029-Lakehouse-AI-Data
- Commit được nộp: code và log tại `3309087` (`33090875da827ad8c59528c9df3216f130c0fbdc`); báo cáo này nằm ở commit ngay sau đó.
- Môi trường thực tế: Windows 11 Home (10.0.26300); virtualenv `.venv` tạo bằng Python 3.10.0; numpy 2.0.2, pytest 8.4.2 (khớp `lab/config/requirements.txt`).

## 2. Tóm tắt cách làm

Toàn bộ bài làm nằm trong [`lab/src/template.py`](../../lab/src/template.py); không sửa engine, raw-data hay test (`check_frozen.py` báo `FROZEN OK: 17/17`). Ngoài 7 TODO, tôi thêm ba hàm phụ để tránh lặp code giữa các milestone: `_resolve_base_dir` (dùng thư mục được truyền vào hoặc tạo thư mục tạm), `_load_chunks` (đọc JSON trong `raw-data` và gắn `chunk_hash = compute_chunk_hash(text)` cho từng chunk) và `_text_of` (lấy text theo `chunk_id`).

Ý tưởng chung của bài:

- **Ghim run manifest:** mỗi lượt chạy AI lưu một file JSON gồm `snapshot_id`, `model_id`, `dimension`, `prompt_version`, `index_version`. Khi cần điều tra, đọc manifest từ đĩa rồi time travel đúng snapshot đó.
- **Đọc snapshot:** snapshot là danh sách trỏ tới các data file bất biến, không phải bản sao dữ liệu. `read_rows(snapshot_id=...)` chỉ đọc, không dời con trỏ `current-snapshot-id` (khác với `rollback_to_snapshot` là một commit).
- **Xóa logic/vật lý:** `logical_delete` chỉ tạo snapshot mới không tham chiếu dòng bị xóa; `expire_snapshots` bỏ snapshot cũ khỏi metadata; chỉ `remove_orphan_files` mới xóa file trên đĩa.
- **Cập nhật vector theo content hash:** chỉ embed khi khóa `(chunk_hash, model_id, dimension)` chưa tồn tại, đồng thời giữ mọi hàng vector cũ.

Đã hoàn thành CP0, CP1–CP5 và Stretch S1.

**Giới hạn của engine mô phỏng:** metadata/manifest là JSON và data là JSONL, không phải Iceberg/Parquet thật nên DuckDB/Spark không mở trực tiếp được; sidecar trong `puffin/` là JSON mô phỏng deletion vector, không phải Puffin binary; bucket dùng MD5 thay vì Murmur3; catalog là file `catalog.json` cục bộ với khóa writer + `os.replace`, không phải REST Catalog phân tán. `DeterministicMrlEmbedder` sinh vector từ hash token, không tải Qwen, nên chỉ dùng để đếm số lần gọi chứ không đánh giá được chất lượng truy hồi.

## 3. Kết quả và bằng chứng

Code: [`lab/src/template.py`](../../lab/src/template.py). Log: [`pytest-core.txt`](../../lab/results/pytest-core.txt) (`8 passed, 2 deselected`), [`pytest-edge.txt`](../../lab/results/pytest-edge.txt) (`20 passed`), [`pytest-stretch.txt`](../../lab/results/pytest-stretch.txt) (`2 passed, 8 deselected`), manifest [`run_manifest.json`](../../lab/results/run_manifest.json). Tất cả chạy bằng `.venv/Scripts/python.exe` tại commit `3309087`.

Lệnh đã chạy:

```bash
python lab/tools/check_frozen.py
python lab/src/template.py
python lab/tools/test_lab.py lab/tests/autograder -q -m "not stretch"
python lab/tools/test_lab.py lab/tests/test_edge_cases.py lab/tests/test_frozen.py -q
python lab/tools/test_lab.py lab/tests/autograder -q -m stretch
```

### M1 — Time Travel và Run Manifest

- Hàm: `build_run_manifest`, `run_time_travel_proof`. Kiểm tra: `python lab/tools/test_lab.py lab/tests/autograder -k m1 -q` → `2 passed`.
- Quan sát: nạp corpus v1 được `snap_v1 = 1001`; ghi `run_manifest.json` ghim `snapshot_id = 1001`; `replace_rows_by_key` với corpus v2 tạo `snap_v2 = 1002`. Đọc lại manifest từ đĩa rồi `read_rows(snapshot_id=1001)`:
  - Snapshot cũ: `"...Phi dich vu COD ap dung la 1.5% gia tri don hang tai 12 buu cuc Ha Noi."`
  - Latest: `"...Phi dich vu COD cap nhat thanh 2.0% gia tri don hang ap dung tu thang 12/2026."`
  - `current_snapshot_id` sau khi đọc vẫn là `1002` → `read_did_not_rollback = True`; snapshot cũ trả đủ 8 `chunk_hash`.
- Giải thích: time travel là thao tác đọc nên không đổi trạng thái bảng; manifest đóng vai trò "hóa đơn" của lượt chạy để tái lập chính xác đầu vào index của câu trả lời 1.5% hôm trước, dù bảng hiện tại đã là 2.0%.

### M2 — Direct Path và Catalog

- Hàm: `run_direct_vs_catalog_drill`. Kiểm tra: `-k m2` → `1 passed`.
- Quan sát: `DirectPathTableReader(table.metadata_path).read_rows()` trả 8 dòng; `write_rows(...)` ném `PermissionError` → `direct_write_blocked = True`. Ghi thêm `CHUNK-OPS-05A` qua `catalog.load_table(...).append_rows(...)` → 9 dòng, `snap_after > snap_before`.
- Giải thích: đọc thẳng file metadata giống `iceberg_scan(path)` của DuckDB — đọc được nhưng không có ai bảo vệ con trỏ phiên bản. Ghi phải đi qua catalog vì catalog thực hiện compare-and-swap trên số phiên bản metadata, nên hai writer đồng thời không thể ghi đè nhau (test edge `test_catalog_cas_rejects_stale_concurrent_writer` cũng xác nhận điều này).

### M3 — Delete-But-Still-There

- Hàm: `run_delete_but_still_there_drill`. Kiểm tra: `-k m3` → `2 passed`.
- Quan sát (theo dõi file `recall_file` trả về từ commit riêng của `CHUNK-RECALL-01`):

| Pha                                 | Latest có chunk | Snapshot cũ đọc được | File trên đĩa |
| ----------------------------------- | --------------- | -------------------- | ------------- |
| Sau `logical_delete`                | False           | True                 | True          |
| Sau `expire_snapshots(keep_last=1)` | False           | False (`KeyError`)   | True          |
| Sau `remove_orphan_files()`         | False           | False                | False         |

`remove_orphan_files` trả về `['data/part-130a342d07.jsonl']` (tên file ngẫu nhiên theo lượt chạy).

- Giải thích: DELETE trong lakehouse là xóa logic — chỉ "mục lục" mới không nhắc tới dòng đó, còn data file bất biến vẫn ở nguyên chỗ và snapshot cũ vẫn trỏ tới. Expire chỉ xóa "mục lục cũ" trong metadata; file chỉ thực sự bị xóa khi không còn snapshot sống nào tham chiếu. Với dữ liệu thu hồi pháp lý (ở đây là danh sách số điện thoại), chỉ chạy DELETE rồi báo "đã xóa" là sai: ai có quyền đọc thẳng storage hoặc rollback vẫn thấy dữ liệu.

### M4 — Hash-Keyed Incremental Re-Embed

- Hàm: `reembed_incremental` (driver `run_hash_keyed_reembed_drill` được cấp sẵn). Kiểm tra: `-k m4` → `2 passed`.
- Quan sát: số lần gọi embedder lần lượt **8** (v1, 64d), **2** (v2, 64d) và **8** (v2, 128d); tổng **18** hàng vector; có cả 64d và 128d.
- Giải thích: v2 chỉ đổi text của `CHUNK-COD-01A` và `CHUNK-COD-01B`, nên chỉ hai `chunk_hash` mới → 2 lần gọi. Khi chuyển sang 128d, `dimension` nằm trong khóa nên cả 8 chunk đều là khóa mới → 8 lần gọi. Kết quả khởi tạo bằng `list(existing_embeddings)` nên 10 hàng 64d cũ vẫn còn bên cạnh 8 hàng 128d, cho phép chuyển index dần mà không gián đoạn truy hồi.

### M5 — Partition Pruning

- Hàm: `run_partition_pruning_drill`. Kiểm tra: `-k m5` → `1 passed`.
- Quan sát: bảng `partition_spec={"depot_buckets": 4, "region_truncate": 2}`, mỗi bưu cục một lần `append_rows` → 4 data file. Giá trị partition thực tế:

| Bưu cục | `bucket(4, depot_id)` | `truncate(2, region)` | Lọc `HN-CG` + `HN` |
| ------- | --------------------- | --------------------- | ------------------ |
| HN-CG   | 1                     | HN                    | scan               |
| HN-DD   | 0                     | HN                    | prune (sai bucket) |
| SG-Q1   | 0                     | SG                    | prune              |
| DN-HC   | 3                     | DN                    | prune              |

Plan: `total_files = 4`, `files_scanned = 1`, `files_pruned = 3`, `matched_chunk_ids = ['CHUNK-COD-01A', 'CHUNK-COD-01B']`.

- Giải thích: engine chỉ đọc partition summary trong manifest để loại file chắc chắn không khớp, không cần mở data file. HN-DD cùng prefix `HN` nhưng bị loại nhờ bucket khác, cho thấy kết hợp hai transform lọc chặt hơn dùng một transform.

### Stretch S1: v2→v3 (tùy chọn, +5)

- Hàm: `run_v2_to_v3_upgrade_drill`. Kiểm tra: `python lab/tools/test_lab.py lab/tests/autograder -m stretch -q` → `2 passed` ([log](../../lab/results/pytest-stretch.txt)).
- Quan sát: sau `upgrade_to_v3()` `format_version = 3`; `logical_delete(["CHUNK-SLA-04B"])` tạo sidecar `puffin/dv-*.json`; snapshot v2 đọc được **8** dòng, snapshot v3 **7** dòng, mọi dòng ở v3 đều có `_row_id`.
- Giải thích: ở v3 lệnh xóa không viết lại data file mà ghi một deletion vector liệt kê `_row_id` bị xóa; khi đọc, engine lọc các row ID đó. `_row_id` là định danh ổn định của từng dòng (row lineage), giúp deletion vector trỏ đúng dòng qua các phiên bản. Sidecar ở đây là JSON mô phỏng, không phải Puffin chuẩn.

## 4. Quyết định kỹ thuật

**Khóa embedding là `(chunk_hash, model_id, dimension)` và giữ nguyên các hàng cũ (M4).**

- Đầu vào: danh sách chunk (có `chunk_hash`), các hàng embedding hiện có, embedder, `model_id`, `dimension`. Đầu ra: hàng cũ + hàng mới cho các khóa chưa có.
- Vì sao không dùng `chunk_id` làm khóa: `chunk_id` không đổi khi text đổi (COD-01A ở v1 và v2 cùng id) nên sẽ bỏ sót nội dung mới. Hash nội dung đổi ngay khi text đổi và trùng khi text giống nhau.
- Vì sao đưa `model_id` và `dimension` vào khóa: cùng một text nhưng model/dimension khác cho vector khác, không thể dùng lẫn.
- Đánh đổi: giữ các hàng cũ làm kho vector lớn dần (18 hàng thay vì 8), đổi lại cutover 64d→128d an toàn và có thể quay lại. Trong production cần bước dọn hàng cũ sau khi index mới ổn định; engine của lab không có bước này.

**Ghi chunk thu hồi trong commit riêng (M3).** `append_rows` trả về đúng đường dẫn data file của commit, nên tách commit giúp theo dõi file đó bằng `Path.exists()`. Nếu chunk thu hồi nằm chung file với 8 chunk khác, engine v2 sẽ ghi position delete thay vì bỏ cả file, và `remove_orphan_files` sẽ không xóa file vì 8 dòng còn lại vẫn được tham chiếu. Ngoài thực tế, muốn xóa vật lý một dòng nằm trong file chung thì cần rewrite/compaction file đó trước khi expire và dọn orphan.

**Phân biệt production và mô phỏng:** catalog thật (REST/Glue/Nessie) chạy CAS phía server; ở đây là file JSON cục bộ có khóa. Snapshot expiration thật thường giữ theo thời gian (ví dụ 7 ngày) và có thể gắn tag cho snapshot cần giữ lâu để kiểm toán; lab dùng `keep_last=1` để quan sát ngay.

## 5. Khó khăn và cách xử lý

- **numpy 2.0.2 không cài được trên Python 3.13.** Python mặc định của máy là 3.13.5, mà `numpy==2.0.2` không có wheel cho bản này. Lần chạy thử đầu tiên tôi dùng Python toàn cục với numpy 2.2.6 (test vẫn đạt) nhưng không khớp môi trường của đề. Cách xử lý: tạo `.venv` bằng `py -3.10 -m venv .venv`, cài `requirements.txt` (numpy 2.0.2, pytest 8.4.2), chạy lại FROZEN, smoke và cả ba bộ test rồi ghi đè log. Log nộp là log trong `.venv`.
- **Cảnh báo CRLF khi commit log.** `Tee` trên Windows ghi CRLF; Git đổi sang LF theo `.gitattributes`. Đây chỉ là cảnh báo, không ảnh hưởng nội dung log hay FROZEN (log không thuộc danh sách khóa).

## 6. Tự đánh giá và sử dụng AI

| Tiêu chí   | Điểm tối đa | Tự đánh giá | Bằng chứng                                            |
| ---------- | ----------: | ----------- | ----------------------------------------------------- |
| CP1 / M1   |          25 | Đạt         | 2/2 test, 1.5% / 2.0%, current = 1002                 |
| CP2 / M2   |          10 | Đạt         | 1/1 test, 8 dòng đọc, ghi bị chặn, 9 dòng sau catalog |
| CP3 / M3   |          25 | Đạt         | 2/2 test, bảng ba pha ở mục 3                         |
| CP4 / M4   |          25 | Đạt         | 2/2 test, 8/2/8 lần gọi, 18 hàng, có 64d và 128d      |
| CP5 / M5   |          15 | Đạt         | 1/1 test, 4 file, prune 3                             |
| S1 (bonus) |          +5 | Đạt         | 2/2 test stretch, 8/7 dòng, `_row_id`, sidecar        |

Điều kiện bắt buộc M1, M3, M4 đều đạt. Tôi chưa chạy notebook `lab19_lakehouse_walkthrough.ipynb` và chưa thử SQL DuckDB tham khảo trên một bảng Iceberg thật.

**Sử dụng AI:** dùng Claude Code (model Claude Opus 5.5) để:

- Giải thích khái niệm lakehouse, snapshot, catalog, xóa logic/vật lý, partition pruning và embedding gia tăng.
- Viết code cho TODO 1–7 trong `template.py`.
- Tạo virtualenv, chạy test, lưu log.

Cách tôi tự kiểm chứng: chạy `check_frozen.py` (17/17 OK), smoke run và cả ba bộ test trong `.venv`. Mọi số liệu trong báo cáo lấy từ output chạy thật tại commit `3309087`. Tôi đọc lại code từng milestone và đối chiếu với giải thích để có thể trả lời vấn đáp.

## 7. Tài liệu tham khảo

- Tài liệu đi kèm repo: `README.md`, `docs/student_guide.md`, `docs/exercises.md`, `docs/CHECKPOINTS.md`, `docs/RUBRIC.md`, `docs/references/README.md`, và mã nguồn `lab/src/lakehouse_engine.py`.
- Apache Iceberg Table Spec: https://iceberg.apache.org/spec/
- Apache Iceberg Puffin Spec: https://iceberg.apache.org/puffin-spec/
- Không dùng code hoặc dữ liệu từ nguồn ngoài.
