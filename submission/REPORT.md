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

**B1.** Bảng cấu hình (`results/sweep.csv`, kèm `results/pareto.png`):

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS | Nguồn |
|---|---|---:|---:|---:|---|---:|---:|---|
| pg-hnsw | mặc định (`m=16,ef=64`) | 95.2 | 371.1 | 838.9 | `ef_search=20` | 0.9103 | 1250.2 | `sweep.csv` d.3 |
| pg-vchordrq | mặc định (`lists=300`) | 25.1 | 394.4 | 876.5 | `probes=10` | 0.9047 | 484.2 | `sweep.csv` d.14 |
| qd-int8 | mặc định (`m=16,ef=64,int8`) | 28.5 | 755.0 | 802.2 | `ef=32` | 0.9085 | 672.9 | `sweep.csv` d.19 (d.8 `ef=64`: 0.9545 / 1086.5) |

VectorChord so với HNSW: `pg-vchordrq` build nhanh hơn **3,79×** (`25.1 s` vs `95.2 s`, d.14 & d.3) nhờ gom cụm IVF + nén RaBitQ song song; đổi lại tại recall ≥ 0,90 QPS thấp hơn **2,58×** (`484.2` vs `1250.2`, `p99 = 48.15` vs `16.75 ms`) vì phải quét 10 cụm rồi rescore vector gốc, và dễ bị trôi tâm cụm. `halfvec`: chưa đo trực tiếp; về cơ chế, lưu float16 (2 B/chiều thay vì 4 B) giảm ~50% dung lượng phần vector trong index, giúp nhiều trang đồ thị vừa `shared_buffers`/CPU cache hơn, giảm cache miss và băng thông bộ nhớ nên QPS có thể tăng.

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
| 1 (9,78%) | `post-filter` (2) / `rls` (6) | 0.381 / 0.381 | 0.363 / 0.363 | 2.875 / 24.412 | 0 / 0 | HNSW index scan |
| 1 (9,78%) | `iter-strict` (3) / `rls-iter` (7) | 1.000 / 1.000 | 0.896 / 0.896 | 14.207 / 36.971 | 0 / 0 | HNSW index scan |
| 1 (9,78%) | `iter-relaxed` (4) | 1.000 | 0.909 | 15.600 | 0 | HNSW index scan |
| 1 (9,78%) | `exact-btree` (5) | 1.000 | 1.000 | 34.967 | 0 | btree bitmap + sort |
| 1 (9,78%) | `qdrant` (8) | 1.000 | 0.993 | 8.760 | 0 | filtered HNSW (`17605 > ~2560`) |
| 18 (1,04%) | `post-filter` (9) / `rls` (13) | 0.043 / 0.043 | 0.042 / 0.042 | 23.611 / 30.295 | 0 / 0 | HNSW index scan |
| 18 (1,04%) | `iter-strict` (10) / `rls-iter` (14) | 1.000 / 1.000 | 0.887 / 0.887 | 37.494 / 41.998 | 0 / 0 | HNSW index scan |
| 18 (1,04%) | `iter-relaxed` (11) | 1.000 | 0.923 | 24.999 | 0 | HNSW index scan |
| 18 (1,04%) | `exact-btree` (12) | 1.000 | 1.000 | 15.201 | 0 | btree bitmap + sort |
| 18 (1,04%) | `qdrant` (15) | 1.000 | 1.000 | 7.608 | 0 | payload exact (`1864 ≤ ~2560`) |
| 95 (0,20%) | `post/iter/exact` (16–19) | 1.000 | 1.000 | 11.748–16.996 | 0 | btree bitmap + sort |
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

Công cụ đã dùng, dùng vào việc gì, phần nào bạn tự kiểm lại bằng số đo: Đã sử dụng google antigravity, dùng để hỏi vì sao xuất hiện error tại qd-int8, phát hiện ra nguyên nhân windows spawn mất nhiều thời gian hơn so với giá trị được quy định trong code.
