# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Phan Hải Đăng · MSSV: 2A202603409 · Mã học viên (`--team`): 2A202603409

Máy đo: CPU i7-7700HQ, số lõi 4, RAM 24GB, hệ điều hành Windows 10 (client Phần D chạy trên WSL2 Ubuntu nối cùng Docker container), compose dùng (`compose.yaml` hay thêm `compose.small.yaml`): thêm compose.small.yaml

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

**B1.** Bảng cấu hình (`results/sweep.csv`, kèm `results/pareto.png`):

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS | Nguồn |
|---|---|---:|---:|---:|---|---:|---:|---|
| pg-hnsw | mặc định (`m=16,ef=64`) | 95.2 | 371.1 | 838.9 | `ef_search=20` | 0.9103 | 1250.2 | `sweep.csv` d.3 |
| pg-vchordrq | mặc định (`lists=300`) | 25.1 | 394.4 | 876.5 | `probes=10` | 0.9047 | 484.2 | `sweep.csv` d.14 |
| qd-int8 | mặc định (`m=16,ef=64,int8`) | 28.5 | 755.0 | 802.2 | `ef=32` | 0.9085 | 672.9 | `sweep.csv` d.19 (d.8 `ef=64`: 0.9545 / 1086.5) |

VectorChord so với HNSW: `pg-vchordrq` build nhanh hơn **3,79×** (`25.1 s` vs `95.2 s`, d.14 & d.3) nhờ gom cụm IVF + nén RaBitQ song song; đổi lại tại recall ≥ 0,90 QPS thấp hơn **2,58×** (`484.2` vs `1250.2`, `p99 = 48.15` vs `16.75 ms`) vì phải quét 10 cụm rồi rescore vector gốc, và dễ bị trôi tâm cụm. `halfvec`: đo thực tế trên `results/churn-pg-halfvec-20261208-095123.json` cho `index_mb = 185.6 MB` so với `371.1 MB` của `pg-hnsw` (`results/churn-pg-hnsw-20261208-101040.json`), tức **giảm đúng 50%** dung lượng index và giảm RAM container từ `877.2` xuống `690.6 MB` vì lưu float16 (2 B/chiều thay vì 4 B), giúp nhiều trang đồ thị vừa `shared_buffers`/CPU cache hơn, giảm băng thông bộ nhớ và cache miss khi duyệt cạnh HNSW nên QPS có thể tăng.

**B2.** Ba lần chạy lại cùng điểm (`qd-int8, ef=64`, `results/sweep.csv` d.8–10): QPS `1086.5 / 1063.5 / 965.1` (biên độ `121.4 QPS` ≈ 11,7%, tức ±5,8%), recall `0.9545` không đổi. Khác biệt tối thiểu đáng tin giữa hai cấu hình: chênh lệch QPS phải **> 15–20%** (vượt biên nhiễu ~12% giữa các lần lặp trên máy đo).

**B3.** Bảng PaySim (`results/fraud.csv`, dòng đại diện; mỗi cấu hình ANN build lặp 3–4 lần):

| index | tham số (`fraud.csv`) | recall@k | fill | catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| none | `exact` (d.2) | 1.0000 | 1.0000 | 0.8915 | 0.9796 | 29.750 |
| hnsw (`m=16,ef=64`) | `ef_search=5` (d.3) | 0.4724 | 0.5006 | 0.8674 | 0.9641 | 2.604 |
| hnsw (`m=16,ef=64`) | `ef_search=40` (d.6) | 0.9502 | 1.0000 | 0.8864 | 0.9790 | 2.780 |
| hnsw (`m=16,ef=64`) | `ef_search=100` (d.7) | 0.9590 | 1.0000 | 0.8897 | 0.9794 | 3.281 |
| hnsw (`m=4,ef=16`) | `ef_search=5` (d.22) | 0.4265 | 0.5003 | 0.8259 | 0.9522 | 2.494 |
| hnsw (`m=4,ef=16`) | `ef_search=10` (d.23) | 0.8056 | 1.0000 | 0.8409 | 0.9689 | 2.426 |
| hnsw (`m=4,ef=16`) | `ef_search=40` (d.25) | 0.8407 | 1.0000 | 0.8646 | 0.9741 | 2.513 |
| ivfflat (`lists=265`) | `probes=1` (d.44) | 0.8802 | 0.9992 | 0.8911 | 0.9782 | 3.058 |
| ivfflat (`lists=265`) | `probes=4` (d.46) | 0.9983 | 1.0000 | 0.8915 | 0.9796 | 5.514 |

- **B3a.** `fill < 1` xảy ra ở `hnsw ef_search=5 < k=10` (d.3, 8, 13, 18, 22, 26, 30: `fill = 0.5003–0.5007` vì danh sách ứng viên chỉ giữ tối đa 5 nút) và `ivfflat probes=1–2` (d.34, 39, 44, 45: `fill = 0.9992–0.9999` vì vài cụm có < 10 dòng). Không có exception; production phát hiện bằng metric `fill_rate = rows_returned / k` (cảnh báo khi tỉ lệ truy vấn trả `< k` vượt 0,1%).
- **B3b.** So với exact (`catch@1% = 0.8915`, d.2): (i) `m=16, ef_search=5` qua 3 lần build (d.3, 8, 13) mất ~52% `recall` (`0.4724–0.4830`) nhưng `catch@1%` chỉ giảm ~2,3 điểm % (`0.8663–0.8692`, rất ổn định) vì đồ thị dày vẫn giữ được ~5 hàng xóm sát nhất — nơi trọng số `1/(dist + 0,001)` tập trung; (ii) `m=4, ef_construction=16` qua 4 lần build ở `ef_search=10` (d.19, 23, 27, 31) có `recall = 0.7518–0.8510` cao hơn nhưng `catch@1%` tụt tới `0.8409` (-5,1 điểm %) và dao động `4,4 điểm %` giữa các build (`6,1 điểm %` ở `ef=5`, d.18–30) vì đồ thị thưa dễ kẹt cục bộ, trượt mất hàng xóm hạng 1–3. Kết luận: đặt SLO trên **cả `recall@k` (giám sát kỹ thuật tức thời) lẫn `catch@1%` (hiệu quả nghiệp vụ định kỳ)**.
- **B3c.** Trên 70K dòng PaySim, `exact` (`p99 = 29.75 ms`, d.2) đã vượt 25 ms, còn `hnsw m=16 ef=40` (`p99 = 2.198–2.780 ms`, d.6, 16) nhanh hơn ~11–13,5× mà chỉ đổi ~0,4 điểm % catch; `ivfflat probes=4` (`5.514 ms`, d.46) giữ nguyên catch. Ở quy mô 100 triệu dòng (~1 428×), exact tuyến tính mất ~42,5 s (chưa kể tràn RAM ở số chiều lớn), nên ANN là bắt buộc.
- **B3d.** Gian lận PaySim trôi mạnh theo tuần: bộ nhớ cũ không có hàng xóm của thủ đoạn mới làm tụt `catch@1%` âm thầm. Do đó Phần D yêu cầu `insert_lag_p99_s ≤ 2 s` để ca gian lận vừa xác nhận chặn ngay giao dịch tiếp theo (và index IVF cần rebuild định kỳ khi tâm cụm lệch).

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`, d.2–22, 180K dòng, `k=10, ef_search=40`):

| chi nhánh (tỉ lệ) | chế độ (dòng) | fill | recall | p99 (ms) | `foreign_rows` | `plan` |
|---|---|---:|---:|---:|---:|---|
| 1 (9,78%, 17 605) | `post-filter` (2) / `rls` (6) | 0.381 / 0.381 | 0.363 / 0.363 | 2.875 / 24.412 | 0 / 0 | HNSW index scan |
| 1 (9,78%) | `iter-strict` (3) / `rls-iter` (7) | 1.000 / 1.000 | 0.896 / 0.896 | 14.207 / 36.971 | 0 / 0 | HNSW index scan |
| 1 (9,78%) | `iter-relaxed` (4) | 1.000 | 0.909 | 15.600 | 0 | HNSW index scan |
| 1 (9,78%) | `exact-btree` (5) | 1.000 | 1.000 | 34.967 | 0 | btree bitmap + sort |
| 1 (9,78%) | `qdrant` (8) | 1.000 | 0.993 | 8.760 | 0 | filtered HNSW (`17605 > ~2560`) |
| 18 (1,04%, 1 864) | `post-filter` (9) / `rls` (13) | 0.043 / 0.043 | 0.042 / 0.042 | 23.611 / 30.295 | 0 / 0 | HNSW index scan |
| 18 (1,04%) | `iter-strict` (10) / `rls-iter` (14) | 1.000 / 1.000 | 0.887 / 0.887 | 37.494 / 41.998 | 0 / 0 | HNSW index scan |
| 18 (1,04%) | `iter-relaxed` (11) | 1.000 | 0.923 | 24.999 | 0 | HNSW index scan |
| 18 (1,04%) | `exact-btree` (12) | 1.000 | 1.000 | 15.201 | 0 | btree bitmap + sort |
| 18 (1,04%) | `qdrant` (15) | 1.000 | 1.000 | 7.608 | 0 | payload exact (`1864 ≤ ~2560`) |
| 95 (0,20%, 358) | `post/iter/exact` (16–19) | 1.000 | 1.000 | 11.748–16.996 | 0 | btree bitmap + sort |
| 95 (0,20%) | `rls` (20) / `rls-iter` (21) | 1.000 / 1.000 | 1.000 / 1.000 | 22.850 / 21.058 | 0 / 0 | btree bitmap + sort |
| 95 (0,20%) | `qdrant` (22) | 1.000 | 1.000 | 6.099 | 0 | payload exact (`358 ≤ ~2560`) |

- **C1.** Fill kỳ vọng (`ef_search × share / k`, `ef=40, k=10`) khớp sát số đo `post-filter`/`rls` (`results/branch.csv`): chi nhánh 1 (9,78%) tính tay `0.391` vs đo `0.381` (d.2, 6); chi nhánh 18 (1,04%) tính tay `0.0416` vs đo `0.043` (d.9, 13) — nhân viên chi nhánh 1% đa số chỉ thấy màn hình trống (TB 0,43 dòng/truy vấn); chi nhánh 95 (0,20%) tính tay `0.008` nhưng đo `1.0` (d.16, 20) do planner đổi sang `btree`. Kiểm thử chỉ đếm `foreign_rows = 0` báo đạt ở d.9, 13 dù `fill = 0.043`, `recall = 0.042` (hệ thống hỏng im lặng); phải kiểm đồng thời `foreign_rows = 0`, `fill = 1.0`, `recall ≥ 0,90`.
- **C2.** Ở chi nhánh 95 (358 dòng, d.16–21), planner chọn `btree bitmap + sort` (exact trên toàn chi nhánh → `recall = 1.0`, `p99 = 11.748–22.850 ms`). Ở chi nhánh 18 (1 864 dòng), `exact-btree` (d.12) vẫn rẻ (`p99 = 15.201 ms`, nhanh hơn cả iterative scan); nhưng ở chi nhánh 1 (17 605 dòng), `exact-btree` (d.5) tốn `p99 = 34.967 ms` (> 25 ms). Luật chọn đường: đặt ngưỡng `T ≈ 2 000–3 000` dòng (~1–1,5% bảng) — `≤ T` dùng `exact-btree`, `> T` dùng HNSW `iterative_scan`.
- **C3.** Ở chi nhánh 18 hẹp (d.10–11), `iterative-relaxed` giảm `p99` từ `37.494` xuống `24.999 ms` (~1,5×, đạt SLO) và nâng `recall` từ `0.887` lên `0.923` so với `iterative-strict` (ở chi nhánh 1, d.3–4, p99 tương đương `14.207` vs `15.600 ms`). Đánh đổi: `relaxed` nới lỏng thứ tự ứng viên nên bắt buộc bọc CTE `MATERIALIZED` để sắp xếp lại bên ngoài theo khoảng cách thật; nếu quên, top-k bị đảo hạng (hàng xóm xa lên đầu), làm sai lệch điểm gian lận.
- **C4.** Kết quả `leak` (`results/leak-20261207-214555.json`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
|---|---:|---:|---|
| `analyst + SET LOCAL branch` | 1864 | 0 | An toàn: đúng 1 864 dòng chi nhánh 18. |
| `analyst`, quên đặt branch | 0 | 0 | Fail-closed: thiếu ngữ cảnh → 0 dòng. |
| `pool`: request trước `SET` session, sau quên | 17605 | 17605 | Rò chéo chi nhánh 1 do session bám trên connection. |
| view superuser (`security_invoker=false`) | 180000 | 178136 | Rò toàn ngân hàng: view chạy quyền owner bỏ qua RLS. |
| view `security_invoker=true` | 1864 | 0 | Đã sửa: view chạy quyền người gọi, giữ RLS. |
| hàm `SECURITY DEFINER` (top-k) | 10 | 8 | Rò 8/10 dòng lạ: hàm chạy quyền owner. |
| hàm `SECURITY INVOKER` (top-k) | 2 | 0 | Đã sửa: 0 dòng lạ (chỉ thiếu fill do post-filter). |
| role `BYPASSRLS` (`etl_job`) | 180000 | 178136 | Đúng thiết kế cho ETL, cần quản lý trong danh sách audit. |

  Sửa và CI test cho 4 đường lách (`docs/GUIDE.md` mục 2.4): (1) *Pool:* dùng `SET LOCAL` trong transaction + `DISCARD ALL`/`RESET` khi trả pool; CI: tx1 đặt `branch_id=1`, commit, tx2 cùng connection không đặt branch dưới `analyst` → assert `count(*) = 0`. (2) *View:* `WITH (security_invoker = true)`; CI: kiểm `pg_class.reloptions` mọi view trên `tx_branch` và truy vấn bằng `analyst` → assert `foreign_rows = 0`. (3) *Hàm `SECURITY DEFINER`:* mặc định `SECURITY INVOKER`; CI: quét `pg_proc` (`prosecdef = true`) ngoài allowlist và gọi hàm bằng `analyst` → assert `foreign_rows = 0`. (4) *Role `BYPASSRLS`:* app chạy `NOBYPASSRLS` (`analyst`), tách riêng ETL; CI: kiểm `pg_roles` assert app `rolbypassrls=false AND rolsuper=false` và danh sách `rolbypassrls=true` khớp allowlist.
- **C5.** Trên `results/branch.csv`, Qdrant dùng `filtered HNSW` (xấp xỉ, `recall=0.993, p99=8.760 ms`) ở chi nhánh 1 (`17 605 > ~2560`, d.8) và tự chuyển sang `payload-index exact` (`recall=1.0, p99=7.608/6.099 ms`) ở chi nhánh 18, 95 (`≤ ~2560`, d.15, 22) — giống hệt luật ở C2. Để bắt buộc filter `branch_id` cho Qdrant (không có RLS): chặn truy cập trực tiếp vào Qdrant (mạng nội bộ/mTLS), mọi request qua **API Gateway** xác thực **JWT có claim `branch_id`** rồi ghi đè cưỡng bức filter `branch_id` (hoặc dùng JWT RBAC của Qdrant). Cái giá: thêm hạ tầng gateway cần vận hành/audit, cộng ~1–2 ms độ trễ, và rủi ro bảo mật chuyển lên tầng ứng dụng (lỗi proxy hay lộ cổng sẽ lộ toàn bộ dữ liệu).

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`, dòng 2) và `results/race-2A202603409-qd-turbo-20261208-103242.json`: `team=2A202603409`, `engine=qd-turbo`, `opt="m=24,ef_construct=100"`, `set="ef=28,oversampling=1.5"` → **`QPS = 1924.3`**, **`p99_ms = 16.03 ms`**, **`recall = 0.9297`**, `ghosts = 0`, `errors = 0`, `slo_met = True`, `score = 1924.3` (1/3 lượt `race`).

`insert_lag_p99_s`: `0.102 s` · `erasure_lag_p99_s`: `0.080 s` · `write_ratio`: `0.996` (`2995/3000` insert, `239/240` khách bị xoá)

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:
1. Từ Phần A3 (`results/ramp.csv`, d.4–6), 16 client vượt xa đầu gối `conc = 4` của `pg-hnsw` (`p99` ở `conc = 16` đã lên `39.69 ms`), nên muốn giữ `p99 ≤ 25 ms` trên 2 lõi buộc phải dùng engine/nén có chi phí duyệt mỗi truy vấn thấp hơn nhiều.
2. Tập dượt `churn` chứng minh cả `pg-hnsw` (`results/churn-pg-hnsw-20261208-101040.json`: `insert_lag p99 = 48.023 s`, chỉ ghi được 45,3%) lẫn `pg-halfvec` (`results/churn-pg-halfvec-20261208-095123.json`: `insert_lag p99 = 40.845 s`, 77,9%) đều trượt nặng luật độ tươi `≤ 2 s` và `p99 > 28 ms` dưới tải ghi đồng thời; trong khi `pg-vchordrq` dù ghi kịp (`0.105 s`) nhưng theo B1 (`results/sweep.csv` d.14) và `churn-pg-vchordrq-20261208-094426.json` lại có `p99 = 56.99 ms` quá chậm.
3. Trong họ Qdrant, `qd-binary` (`churn-qd-binary-20261208-095531.json`) rất nhanh (`2040.5 QPS, p99 = 14.55 ms`) nhưng mất quá nhiều thông tin nên `recall = 0.6678 < 0,90`; `qd-turbo` nén 4-bit cân bằng giữa tốc độ và độ chính xác, và bắt buộc giữ `rescore=1` vì tắt `rescore=0` (`churn-qd-turbo-20261208-101959.json`) làm recall tụt xuống `0.8942`.
4. Tăng tham số build lên `m=24, ef_construct=100` giúp đồ thị dày hơn để dùng mức search rẻ `ef=28, oversampling=1.5`, vừa kéo `QPS` lên `1924.3`, `p99 = 16.03 ms`, vừa tạo biên an toàn `recall = 0.9297` (+0,03 trên ngưỡng `0,90`, vượt biên nhiễu đo lường ở B2 `results/sweep.csv` d.8–10 và tránh rủi ro trượt khi giảng viên chạy lại).
5. Kết hợp Phần C (`results/branch.csv` d.8, 15, 22), Qdrant đạt `fill = 1.0`, `recall = 0.993–1.0` và `p99 = 6.1–8.8 ms` ở mọi cỡ chi nhánh, phù hợp làm tầng tra cứu tốc độ cao khi đặt sau cơ chế kiểm soát `branch_id`.

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn: **Kết hợp (Hybrid)** — **PostgreSQL** sẵn có làm nguồn chân lý (ACID, lưu giao dịch gốc, trạng thái xoá `customer_id`, bảo vệ bằng RLS) + **Qdrant (`qd-turbo`)** tách riêng làm bộ nhớ tra vector nóng sau API Gateway (đồng bộ ghi/xoá qua Outbox/CDC). Lý do: `pgvector` HNSW không nuốt kịp tải ghi đồng thời (`insert_lag p99 = 40,8–48,0 s > 2 s`), còn Qdrant đơn lẻ mất ACID và RLS tầng DB.

1. **Số đo:** Cấu hình chọn `qd-turbo` (`m=24, ef_construct=100; ef=28, oversampling=1.5`) đạt `QPS = 1924.3`, `p99 = 16.03 ms` (≤ 25 ms), `recall = 0.9297` (≥ 0,90), `insert_lag p99 = 0.102 s` (≤ 2 s), `ghosts = 0` (`results/leaderboard.csv` d.2, `results/race-2A202603409-qd-turbo-20261208-103242.json`). Trên PaySim (`results/fraud.csv` d.2, 6, 16), HNSW chất lượng cao giữ `catch@1% = 0.8864–0.8880` (gần sát exact `0.8915`) ở `p99 = 2.2–2.8 ms`. Ở chi nhánh 1% (`results/branch.csv` d.15), Qdrant đạt `fill = 1.0`, `recall = 1.0`, `p99 = 7.608 ms` (vượt `rls` `fill = 0.043` d.13 và `rls-iterative` `p99 = 41.998 ms` d.14).
2. **Cô lập chi nhánh:** Postgres áp `ENABLE`/`FORCE ROW LEVEL SECURITY` fail-closed cho role `analyst` (`NOBYPASSRLS`) và CI kiểm 4 đường lách đã thử trên `results/leak-20261207-214555.json` (`SET LOCAL` chống rò pool 17 605 dòng; view `security_invoker=true` chống rò 178 136 dòng; hàm `SECURITY INVOKER` chống rò 8/10 dòng; audit allowlist `BYPASSRLS`). Với Qdrant (không có RLS), chặn truy cập trực tiếp bằng mạng nội bộ/mTLS; mọi truy vấn đi qua API Gateway xác thực JWT đã ký và ghi đè cưỡng bức filter `branch_id`. Rủi ro còn lại: lỗi cấu hình gateway, lộ cổng nội bộ hoặc trễ đồng bộ thu hồi quyền chi nhánh (giảm thiểu bằng kiểm thử CI tự động và quét mạng định kỳ).
3. **Dữ liệu nhạy cảm và quyền xoá:** Theo **Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15** và **NĐ 356/2025/NĐ-CP** (hiệu lực 01/01/2026; NĐ 13/2023 đã hết hiệu lực theo Điều 42 NĐ 356), lịch sử giao dịch ngân hàng/thẻ là dữ liệu cá nhân nhạy cảm (NĐ 356 Điều 4 khoản 1 điểm k; Điều 4 khoản 2 yêu cầu phân quyền và bảo mật). Vector gắn `customer_id` vẫn giúp xác định khách hàng (không thuộc khử nhận dạng theo Luật 91 Điều 2 khoản 1; mã hoá vẫn là dữ liệu cá nhân theo Điều 12 khoản 1). Khi khách yêu cầu xoá (Luật 91 Điều 4 khoản 1 điểm d, Điều 14 khoản 1), hệ thống ghi lệnh xoá theo `customer_id` trong Postgres rồi đẩy ngay sang Qdrant — đo được `erasure_lag p99 = 0.080 s` và `0 ghost` (`results/race-2A202603409-qd-turbo-20261208-103242.json`), dư rất xa hạn phản hồi 2 ngày làm việc và thực hiện 20 ngày (30 ngày nếu qua bên thứ ba; gia hạn tối đa 1 lần ≤ 20 ngày, NĐ 356 Điều 5 khoản 4). Sau xoá, `VACUUM` ở Postgres (`28.9–33.4 s` trên HNSW, `0.33 s` trên VectorChord) và optimizer gộp segment ở Qdrant dọn bản ghi chết vật lý để chặn khôi phục trái phép (Luật 91 Điều 14 khoản 3). Với hồ sơ giao dịch gốc trong Postgres thuộc ngoại lệ phòng chống tội phạm/luật chuyên ngành (Luật 91 Điều 14 khoản 2, Điều 19 khoản 1 điểm b), chỉ giữ bản gốc ở kho lưu trữ tách biệt (và thông báo chủ thể theo Điều 14 khoản 5), còn **vector trên bộ nhớ nóng Qdrant vẫn bị xoá hẳn** vì không cần cho nghĩa vụ lưu trữ pháp định. Ghi log xử lý, đánh giá hằng năm và báo lộ dữ liệu trong 72 giờ (Luật 91 Điều 23 khoản 1, Điều 27 khoản 1; NĐ 356 Điều 8–9).
4. **Vận hành theo TT 09/2020/TT-NHNN** *(cần pháp chế xác minh văn bản sửa đổi sau năm 2020 trước khi trình ký)*: Luồng phê duyệt thẻ chạy 24/7 không chấp nhận ngừng ngoài kế hoạch nên thuộc **cấp độ 3** (Điều 5 khoản 4 điểm c; nhiều thành phần lấy cấp cao nhất theo khoản 7; lên cấp độ 4 nếu ≥ 10 triệu khách theo khoản 5 điểm b). Vector được xếp **thông tin cá nhân và thông tin bí mật/hạn chế tiếp cận** (Điều 4 khoản 3–4) → bắt buộc mã hoá khi tạo lập, trao đổi, lưu trữ (Điều 8 khoản 3) và chống thất thoát dữ liệu (Điều 8 khoản 4). Do thêm Qdrant là hệ thống thứ hai, phải bổ sung đủ chuẩn cấp độ 3 cho Qdrant + Gateway: tách prod/dev và phân tách khởi tạo–phê duyệt (Điều 20); sao lưu tự động 24 giờ, đưa ra nơi khác ngày làm việc kế tiếp, diễn tập khôi phục hằng năm (Điều 22); log tập trung bất biến 3 tháng trực tuyến / 1 năm sao lưu kèm đồng bộ giờ (Điều 26); tài khoản dịch vụ gắn người chịu trách nhiệm, phân quyền tối thiểu, quản trị qua máy trung gian (Điều 28, 30); thiết kế/kiểm thử an toàn trước go-live (Điều 37, 41–42) và DR thay thế trong 4 giờ (Điều 49–52).
5. **Rollback:** Gắn feature flag điều khiển bước tra vector ở dịch vụ phê duyệt. Khi p99 > 25 ms, lỗi đồng bộ hoặc nghi rò rỉ, tắt cờ (hoặc ngắt mạch tự động sau 25 ms) để quay về luồng rule + ML cũ trong **< 1 phút** mà không mất dữ liệu giao dịch vì Postgres vẫn giữ nguồn chân lý (đáp ứng Điều 41 TT 09/2020).
6. **Giới hạn của bằng chứng:** Số đo chạy trên máy 4 lõi (`compose.small.yaml`, 2 lõi/engine) với benchmark **closed loop** (coordinated omission làm p99 lạc quan hơn lưu lượng thẻ **open loop** thực tế); tập Cohere 100K là vector văn bản Wikipedia (proxy độ khó), chưa đo quy mô trăm triệu giao dịch hay độ trôi phân phối trên luồng insert; TurboQuant 4-bit còn mới nên cần kiểm định lại `catch@1%` trên dữ liệu thẻ thật và pilot theo dõi optimizer nền trước khi mở toàn ngân hàng.

## Ghi chú dùng AI

Công cụ đã dùng, dùng vào việc gì, phần nào bạn tự kiểm lại bằng số đo: Đã sử dụng Google Antigravity để: (1) chẩn đoán nguyên nhân `errors = 8/16` (`client ready after the measurement window started`) do Windows `spawn` chậm hơn `warm = 3.0 s` và chuyển sang chạy client trên WSL2 Ubuntu; (2) giải thích cơ chế kỹ thuật (`pg-hnsw` vs `pg-halfvec`, nén 4-bit của `qd-turbo`, đánh đổi ACID/RLS giữa Postgres và Qdrant); (3) Rà soát đối chiếu điều khoản trong `docs/LEGAL_NOTES.md`. Toàn bộ lệnh benchmark, quyết định chọn cấu hình `qd-turbo`, phương án kiến trúc kết hợp và các lựa chọn phân loại tuân thủ Phần E do tôi tự chạy và quyết định, đồng thời tự đối chiếu lại các con số trong báo cáo với các tệp CSV/JSON trong `results/`.
