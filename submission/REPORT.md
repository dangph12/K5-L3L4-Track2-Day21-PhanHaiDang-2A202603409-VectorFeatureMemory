# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Phan Hải Đăng · MSSV: 2A202603409 · Mã học viên (`--team`): 2A202603409

Máy đo: CPU i7-7700HQ, số lõi 4, RAM 24GB, hệ điều hành Windows 10, compose dùng (`compose.yaml` hay thêm `compose.small.yaml`): thêm compose.small.yaml

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Mạng biên, TLS, Gateway & parse ISO 8583 | 10 | Nhận/giải mã gói tin từ POS và mạng thẻ. |
| Kiểm tra thẻ, hạn mức & số dư (Core Banking) | 20 | Xác thực thẻ và khoá giữ số dư khả dụng ở lõi ngân hàng. |
| Trích xuất feature trực tuyến (velocity 24h) | 15 | Đọc bộ đếm và đặc trưng trước giao dịch từ feature store/cache. |
| Tra vector | ≤ 25 (p99) | Bước bổ sung tìm top-k hàng xóm gần nhất; chỉ được chiếm ~25% tổng ngân sách để không làm tràn 100 ms (quá hạn sẽ phải fallback sang giám sát bất đồng bộ, để lọt gian lận). |
| Rule engine, mô hình ML & quyết định | 15 | Chạy luật cứng và kết hợp điểm vector với mô hình gian lận. |
| Ghi audit log & trả gói phản hồi | 10 | Đẩy log bất đồng bộ vào hàng đợi bền vững và gửi phản hồi. |
| Biên dự phòng (jitter / tail headroom) | 5 | Bù dao động mạng, GC và cộng dồn độ trễ đuôi. |
| **Tổng cộng** | **100** | Ngân sách tối đa của luồng phê duyệt thời gian thực. |

Vì sao SLO đặt trên p99 chứ không phải trung bình: Độ trễ DB có phân phối lệch phải nên trung bình che giấu nghẽn đuôi. Thực tế trên `results/ramp.csv` (`pg-hnsw, ef_search=40`), ở `conc=8` (dòng 5) `mean_ms = 9.86 ms` (< 25 ms) nhưng `p99_ms = 26.75 ms` đã trượt SLO; ở `conc=64` (dòng 8) `p99_ms = 289.72 ms` gấp ~3,8× `mean_ms = 75.71 ms`. Tại 2 000 TPS, 1% giao dịch chậm hơn p99 là 20 giao dịch/giây bị timeout hoặc bỏ qua chấm điểm gian lận; đặt SLO trên p99 còn chặn hiệu ứng khuếch đại độ trễ đuôi qua nhiều bước tuần tự.

**A2.** p50 và p99 của exact search trên PaySim (`results/fraud.csv`, dòng 2, `index=none, setting=exact`, ~70 000 dòng × 10 chiều, 1 client): `p50_ms = 17.883 ms`, `p99_ms = 29.75 ms`. Có cần ANN ở quy mô này không, và từ quy mô nào thì bắt buộc: **Có** trên cấu hình máy đo (2 lõi Postgres với `compose.small.yaml`), vì ngay ở 1 client `p99 = 29.75 ms > 25 ms` đã vượt SLO và quét tuần tự `O(N × d)` sẽ nghẽn nặng khi nhiều client đồng thời. Do thời gian quét tăng tuyến tính theo số dòng, máy này chỉ chịu được tối đa `70 000 × (25 / 29.75) ≈ 58 800` dòng (từ ~60 000 dòng đã cần ANN); ngoại suy lên quy mô ngân hàng 1 triệu – 100 triệu giao dịch, p99 exact search vọt lên ~425 ms – ~42,5 s (chưa tính số chiều lớn hơn), nên ANN là bắt buộc.

**A3.** Đầu gối trong `results/ramp.csv` (`pg-hnsw, ef_search=40`) và `results/ramp.png`: **knee = `conc = 4`** (dòng 4: `qps = 846.0`, `mean_ms = 4.73 ms`, `p99_ms = 11.16 ms`, `server_cores = 1.89/2.0`). Từ `conc = 1 → 2 → 4` (dòng 2–4), QPS tăng mạnh (`376.2 → 715.3 → 846.0`) và vẫn giữ `p99 ≤ 25 ms`; từ `conc = 8` trở đi (dòng 5–8), CPU bão hoà (`1.81–1.94` lõi), QPS đi ngang quanh `811.6–950.5` trong khi hàng đợi đẩy `p99_ms` vượt SLO (`26.75 → 39.69 → 111.81 → 289.72 ms`). Kiểm `L = X × R` so với `conc` (`results/ramp.csv`, dòng 2–8, cột `littles_L` với `R = mean_ms / 1000`): ở `conc = 1, 2, 4, 8, 16, 32, 64` thu được `littles_L = 1.0, 2.0, 4.0, 8.0, 16.02, 32.09, 64.38` — khớp chặt (< 0,6%) đúng bản chất closed loop (sau đầu gối X chạm trần nên tăng `conc` chỉ làm R tăng tuyến tính; lưu ý closed loop có coordinated omission nên p99 thực tế ở open loop sẽ cao hơn). Số replica cho 2 000 TPS giờ cao điểm, kèm cách tính: điểm cao nhất đạt `p99 ≤ 25 ms` là `conc = 4` với `qps = 846.0` (`results/ramp.csv`, dòng 4; `conc = 8` đã có `p99 = 26.75 ms`), nên cần tối thiểu `ceil(2000 / 846.0) = 3` replica (khuyến nghị **4 replica** trong thực tế để có dự phòng N+1 và biên an toàn cho đột biến open loop + tải ghi đồng thời).

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (ít nhất 3, tính cả `pg-hnsw`, có ít nhất 1 Postgres không phải HNSW float32 và 1 Qdrant có nén). Kèm `results/pareto.png`.

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS |
|---|---|---:|---:|---:|---|---:|---:|
| pg-hnsw | mặc định | 95.2 | 371.1 | 838.9 | ef_search=20 | 0.9103 | 1250.2 |
| pg-vchordrq | mặc định | 25.1 | 394.4 | 876.5 | probes=10 | 0.9047 | 484.2 |
| qd-int8 | mặc định | 28.5 | 755.0 | 802.2 | ef=32 | 0.9085 | 672.9 |

VectorChord so với HNSW (thời gian build và cái giá phải trả): _(điền)_. `halfvec` giảm dung lượng bao nhiêu, và vì sao QPS có thể tăng: _(điền)_

**B2.** Ba lần chạy lại cùng một điểm (cấu hình: qd-int8, ef=64: QPS 1086.5/1063.5/965.1, recall 0.9545. Khác biệt tối thiểu đáng tin giữa hai cấu hình: _(điền)_

**B3.** Bảng PaySim (`results/fraud.csv`):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

- **B3a.** Cấu hình có `fill` < 1, vì sao, có exception không, metric production nào phát hiện: _(điền)_
- **B3b.** Mức giảm recall so với mức giảm catch@1% ở (i) `ef_search` nhỏ nhất và (ii) m=4, và cơ chế: _(điền)_
- **B3c.** Exact so với ANN, và lập luận ở quy mô 100 triệu giao dịch: _(điền)_
- **B3d.** Độ trôi theo tuần và liên hệ với luật độ tươi: _(điền)_

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

- **C1.** Fill kỳ vọng tính tay (`ef_search` × tỉ lệ chi nhánh) so với số đo, và vì sao kiểm thử "0 dòng lạ" chưa đủ: _(điền)_
- **C2.** Đường planner chọn ở chi nhánh nhỏ nhất, chi phí exact-btree ở chi nhánh 10%, luật chọn đường theo kích thước chi nhánh: _(điền)_
- **C3.** `iterative-strict` so với `iterative-relaxed`, và vì sao phải sắp xếp lại bên ngoài: _(điền)_
- **C4.** Kết quả `leak` (`results/leak-*.json`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| _(điền)_ | _(điền)_ | _(điền)_ | _(điền)_ |

  Cách sửa và kiểm thử CI cho từng đường lách trong bốn đường ở docs/GUIDE.md mục 2.4: _(điền)_
- **C5.** Cơ chế bắt buộc filter `branch_id` cho Qdrant và cái giá của nó: _(điền)_

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`) và `results/race-*.json` tương ứng: _(điền)_

`insert_lag_p99_s`: _(điền)_ · `erasure_lag_p99_s`: _(điền)_ · `write_ratio`: _(điền)_

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. _(điền)_
2. _(điền)_
3. _(điền)_
4. _(điền)_
5. _(điền)_

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn (pgvector trong Postgres sẵn có / Qdrant tách riêng / kết hợp): _(điền)_

1. **Số đo** (p99, QPS tại recall ≥ 0,90, catch@1% ở cấu hình chọn, fill ở chi nhánh 1%): _(điền)_
2. **Cô lập chi nhánh** (cơ chế, đường rò đã kiểm thử, rủi ro còn lại): _(điền)_
3. **Dữ liệu nhạy cảm và quyền xoá** (dẫn đúng điều, khoản; cơ chế xoá theo `customer_id`; `erasure_lag_p99_s` so với thời hạn; VACUUM và optimizer; khi nào được giữ lại hồ sơ và vector nằm ở đâu): _(điền)_
4. **Vận hành theo TT 09/2020** (cấp độ hệ thống, loại thông tin và mã hoá khi lưu, sao lưu và khôi phục, log, tài khoản dịch vụ; thêm một hệ thống thì phải làm thêm gì): _(điền)_
5. **Rollback** (cách quay lại và thời gian): _(điền)_
6. **Giới hạn của bằng chứng**: _(điền)_

## Ghi chú dùng AI

Công cụ đã dùng, dùng vào việc gì, phần nào bạn tự kiểm lại bằng số đo: _(điền)_
