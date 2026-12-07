# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Vũ Mạnh Hoạch · MSSV: 2A202603500 · Mã học viên (`--team`): 2A202603500

Máy đo: i5-12450HX, 12 lõi, RAM 12GB, Windows, compose dùng: compose.yaml

Quy ước: mọi con số phải có trong `results/`. Ghi đường dẫn tệp và dòng (hoặc tham số) sau mỗi số. 3–5 trang, memo Phần E tối đa 1 trang.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do | 
| ----- | ----- | ----- | 
| Mạng, API Gateway & xác thực | 10 | Chi phí round-trip nội bộ, giải mã TLS và kiểm tra token xác thực. | 
| Nạp hồ sơ & tính đặc trưng (feature) | 20 | Truy vấn lịch sử giao dịch gần nhất của thẻ và tổng hợp các biến đầu vào. | 
| Tra vector | ≤ 25 (p99) | Giới hạn ngân sách dành riêng cho tìm kiếm `k` giao dịch tương tự. | 
| Chấm điểm ML & luật nghiệp vụ | 25 | Chạy mô hình phân loại gian lận và kiểm tra các luật cứng (hạn mức, blacklist). | 
| Ghi audit log & phản hồi | 10 | Lưu vết quyết định phê duyệt và trả kết quả về cổng thanh toán. | 
| Dự phòng (headroom / jitter) | 10 | Bù trừ biến động mạng, garbage collection hoặc tải tăng đột biến. | 

Vì sao SLO đặt trên p99 chứ không phải trung bình: Độ trễ trung bình che giấu phần đuôi dài (long tail) của phân phối độ trễ. Trong luồng phê duyệt thẻ thời gian thực, nếu trung bình thấp nhưng p99 cao, 1% giao dịch chậm nhất sẽ bị timeout hoặc gây nghẽn hàng đợi (head-of-line blocking), làm giảm tỷ lệ giao dịch thành công ở giờ cao điểm.

**A2.** p50 và p99 của exact search trên PaySim (`results/fraud.csv`, dòng `index=none`): `p50_ms = 10.124` ms và `p99_ms = 11.575` ms (`results/fraud.csv`, dòng `index=none, setting=exact`). Có cần ANN ở quy mô này không, và từ quy mô nào thì bắt buộc: Không bắt buộc ở quy mô hiện tại vì `p99 = 11.575` ms vẫn nằm gọn dưới ngưỡng ngân sách `≤ 25` ms. Tuy nhiên, vì exact search có độ phức tạp tuyến tính $O(N)$, khi quy mô dữ liệu tăng gấp \~2–2,5 lần hiện tại (hoặc lên mức hàng triệu đến hàng trăm triệu giao dịch dưới tải đồng thời cao) khiến `p99` vượt ngưỡng 25 ms, việc chuyển sang ANN là bắt buộc.

**A3.** Đầu gối trong `results/ramp.csv` và `results/ramp.png`: Điểm đầu gối nằm ở **`conc=8`** (`results/ramp.csv`, `engine=pg-hnsw, params=ef_search=40, conc=8`). Từ `conc=1` đến `conc=8`, QPS tăng mạnh từ `570.0` lên đỉnh **`2367.4`** trong khi `p99_ms = 7.03` ms (vẫn đạt SLO `≤ 25` ms) và `server_cores = 3.77`. Từ `conc=16` trở đi, CPU bão hòa (`server_cores` quanh `3.90–3.95`), QPS đi ngang rồi giảm (`2366.9` → `2212.9` → `1963.6`), còn `p99_ms` tăng vọt (`15.29` ms ở `conc=16`, vượt SLO lên `35.67` ms ở `conc=32` và `98.3` ms ở `conc=64`).

Kiểm `L=X*R` so với `conc`: Giá trị `littles_L` khớp chặt chẽ với `conc` ở mọi mức tải trong `results/ramp.csv` (ví dụ: `conc=1` có `littles_L=1.0`, `conc=8` có `littles_L=8.0`, `conc=64` có `littles_L=64.13`), chứng tỏ hệ thống đo kiểm tuân thủ đúng định luật Little và không có nghẽn cổ chai ẩn ngoài vòng đo.

Số replica cho 2 000 TPS giờ cao điểm, kèm cách tính:

* Một replica `pg-hnsw` (`ef_search=40`) đạt đỉnh `2367.4` QPS tại `conc=8` với `p99_ms = 7.03` ms (`results/ramp.csv`, dòng `conc=8`).

* Về mặt lý thuyết thuần túy: $\lceil 2000 / 2367.4 \rceil = 1$ replica.

* Tuy nhiên, để giữ tải vận hành an toàn dưới 70–80% công suất đầu gối (tránh bão hòa `3.77` lõi CPU và chừa dư địa cho tác vụ ghi/VACUUM hoặc dự phòng lỗi node N+1): $2367.4 \times 0.7 \approx 1657$ QPS/replica $\Rightarrow$ cần **2 replica** ($\lceil 2000 / 1657 \rceil = 2$).

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (`results/sweep.csv`, trên `95000` dòng, kèm `results/pareto.png`):

| engine | `--opt` | build (s) | dung lượng (MB) | RAM (MB) | `--set` rẻ nhất đạt recall ≥ 0,90 | recall | QPS | 
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | ----- | 
| `pg-hnsw` | mặc định | 57.6 | 371.1 (index) / 380.8 (table) | 885.8 | `ef_search=20` | 0.9064 | 2191.9 | 
| `pg-vchordrq` | mặc định | 9.4 | 394.4 (index) / 380.8 (table) | 876.2 | `probes=10` | 0.9065 | 1719.9 | 
| `qd-int8` | mặc định | 10.1 | 755.0 (`disk_mb`) | 507.5 | `ef=32` | 0.9105 | 2407.8 | 

*(Ghi chú: QPS đo ở mức đồng thời `c=8`, `recall@10`.)*

VectorChord so với HNSW (thời gian build và cái giá phải trả): `pg-vchordrq` build nhanh hơn khoảng 6,1 lần so với `pg-hnsw` (`9.4s` so với `57.6s`). Đổi lại, ở cùng ngưỡng `recall ≥ 0,90`, thông lượng của `pg-vchordrq` thấp hơn khoảng 21,5% (`1719.9` QPS tại `probes=10` so với `2191.9` QPS tại `ef_search=20`), và trên đường cong Pareto (`results/pareto.png`), đường `pg-vchordrq` nằm dưới `pg-hnsw` và `qd-int8` ở hầu hết các mức recall.

`halfvec` giảm dung lượng bao nhiêu, và vì sao QPS có thể tăng: *(Chưa đo thực nghiệm `halfvec`, giải thích theo cơ chế)* `halfvec` (float16) giảm 50% dung lượng lưu trữ vector so với `float32` (từ 4 byte xuống 2 byte mỗi chiều). Khi dung lượng index và dữ liệu nhỏ hơn một nửa, tỷ lệ nằm trọn trong RAM / CPU cache (shared buffers) cao hơn, giảm I/O trang nhớ và băng thông đọc bộ nhớ khi tính khoảng cách, từ đó giúp tăng QPS.

**B2.** Ba lần chạy lại cùng một điểm (cấu hình: `pg-hnsw`, `ef_search=40`, `c=8`, `results/sweep.csv`): QPS lần lượt là `2200.8`, `2208.6`, `2226.8` (trung bình `2212.1`, biên độ dao động `26.0` QPS hay \~1,2%); recall giữ nguyên tuyệt đối `0.9553` ở cả 3 lần. Khác biệt tối thiểu đáng tin giữa hai cấu hình: Với recall (mang tính tất định trên cùng tập truy vấn và index), mọi chênh lệch đều đáng tin; với QPS, chênh lệch giữa hai cấu hình cần lớn hơn mức nhiễu đo lặp lại (\~1,2–2%, tức khoảng `30–45` QPS ở vùng \~2200 QPS) mới có thể kết luận một cấu hình nhanh hơn cấu hình kia.

**B3.** Bảng PaySim (`results/fraud.csv`, `memory=70119` dòng, `queries=9526` trong đó `4526` fraud, `k=10`):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) | 
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | 
| `none` | `exact` | 1.0000 | 1.00 | 0.8915 | 0.9796 | 11.575 | 
| `hnsw` (`m=16, ef_construction=64`) | `ef_search=5` | 0.4802 | 0.50 | 0.8531 | 0.9599 | 1.42 | 
| `hnsw` (`m=16, ef_construction=64`) | `ef_search=10` | 0.9571 | 1.00 | 0.8624 | 0.9746 | 1.39 | 
| `hnsw` (`m=16, ef_construction=64`) | `ef_search=40` | 0.9733 | 1.00 | 0.8780 | 0.9775 | 1.73 | 
| `hnsw` (`m=16, ef_construction=64`) | `ef_search=100` | 0.9789 | 1.00 | 0.8853 | 0.9784 | 1.79 | 
| `hnsw` (`m=4, ef_construction=16`) | `ef_search=5` | 0.4067 | 0.50 | 0.8316 | 0.9426 | 1.00 | 
| `hnsw` (`m=4, ef_construction=16`) | `ef_search=40` | 0.7970 | 1.00 | 0.8593 | 0.9599 | 1.23 | 
| `ivfflat` (`lists=265`) | `probes=1` | 0.8735 | 1.00 | 0.8893 | 0.9781 | 1.15 | 
| `ivfflat` (`lists=265`) | `probes=4` | 0.9983 | 1.00 | 0.8915 | 0.9795 | 1.96 | 
| `ivfflat` (`lists=265`) | `probes=8` | 1.0000 | 1.00 | 0.8915 | 0.9796 | 2.18 | 

* **B3a.** Cấu hình có `fill < 1`: `hnsw.ef_search=5` ở cả hai bản build (`m=16` và `m=4`) đều có `fill = 0.50` (`results/fraud.csv`). Lý do: tham số `ef_search=5` giới hạn kích thước hàng đợi ứng viên của HNSW tối đa 5 phần tử, nhỏ hơn `k=10` nên bộ tìm kiếm chỉ trả về được 5/10 hàng xóm (`fill = 5/10 = 0.50`). Hệ thống **không** ném exception vì đây là hành vi hợp lệ của thuật toán khi `ef_search < k`. Metric production phát hiện được tình trạng này là theo dõi tỷ lệ `fill` (số kết quả trả về thực tế / `k` yêu cầu) hoặc phân bố `result_count < k`.

* **B3b.** Mức giảm recall so với mức giảm `catch@1%`:

  * *(i) `ef_search` nhỏ nhất* (`m=16`, giảm từ `ef_search=100` xuống `ef_search=5`): `recall` giảm mạnh **0.4987** (từ `0.9789` xuống `0.4802`), trong khi `catch@1%` chỉ giảm **0.0322** (từ `0.8853` xuống `0.8531`).

  * *(ii) `m=4`* (so sánh ở cùng `ef_search=40`, từ `m=16` xuống `m=4`): `recall` giảm **0.1763** (từ `0.9733` xuống `0.7970`), trong khi `catch@1%` chỉ giảm **0.0187** (từ `0.8780` xuống `0.8593`).

  * *Cơ chế:* Trong bài toán phát hiện gian lận dựa trên k-NN, điểm rủi ro được tính từ tỷ lệ/khoảng cách của các giao dịch lân cận gần nhất. Ngay cả khi recall tổng thể giảm mạnh hoặc thiếu hàng xóm (`fill=0.50`), những hàng xóm gần nhất (top-1 đến top-5) vẫn thường được giữ lại và đủ để phân biệt cụm giao dịch gian lận với giao dịch thường ở ngưỡng `1%` FPR, nên `catch@1%` suy giảm ít hơn nhiều so với `recall@10`.

  * *Kết luận cho hội đồng:* Nên đặt SLO trên **cả hai** (`recall@k` ở tầng hạ tầng tìm kiếm và `catch@FPR` ở tầng nghiệp vụ). Đặt SLO trên `catch@FPR` phản ánh trực tiếp hiệu quả bắt gian lận cuối cùng, nhưng vẫn cần đặt ngưỡng sàn cho `recall@k` (và `fill`) để phát hiện sớm suy thoái của index trước khi nó kịp làm sụt giảm chất lượng mô hình rủi ro.

* **B3c.** Exact so với ANN, và lập luận ở quy mô 100 triệu giao dịch: Ở quy mô hiện tại (`70119` dòng), exact search (`p99 = 11.575` ms) vẫn đạt SLO `≤ 25` ms và cho chất lượng chuẩn (`catch@1% = 0.8915`, `AUC = 0.9796`). Tuy nhiên, ở quy mô **100 triệu giao dịch** (tăng \~1 426 lần), exact search có độ phức tạp $O(N)$ sẽ khiến `p99` tăng vọt lên mức hàng giây (vượt xa ngân sách 25 ms), đồng thời tiêu tốn băng thông bộ nhớ cực lớn. Khi đó, bắt buộc phải dùng ANN (như HNSW hoặc IVF/VectorChord với độ phức tạp $O(\log N)$ hoặc $O(N/\text{lists})$) để giữ `p99` ổn định dưới ngưỡng SLO mà chỉ đánh đổi một phần rất nhỏ `catch@1%`.

* **B3d.** Độ trôi theo tuần và liên hệ với luật độ tươi: Theo số liệu từ `data/paysim/paysim-stats.json` (in ra qua `lab.py bank-prepare`), tỷ lệ gian lận (`fraud_rate_by_week`) tăng mạnh theo thời gian (concept drift): từ mức thấp ở tuần 0 (`0.00225`), tuần 1 (`0.00149`) và tuần 2 (`0.00335`), tỷ lệ này tăng vọt lên `0.01881` ở tuần 3 và `0.02815` ở tuần 4 (gấp hơn 12 lần tuần 0). Vì cơ chế phát hiện gian lận dựa trên k-NN tìm các giao dịch tương tự trong bộ nhớ vector, nếu dữ liệu trong index bị cũ (`insert_lag` cao hoặc không cập nhật kịp giao dịch mới), truy vấn sẽ chỉ so khớp với dữ liệu lịch sử ít gian lận của tuần 0–2, làm giảm `catch@1%`. Do đó, hệ thống bắt buộc phải duy trì luật độ tươi: nạp liên tục các giao dịch mới xác nhận vào index với độ trễ thấp để bộ nhớ vector phản ánh đúng trạng thái rủi ro hiện tại.

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`, `rows=180000`, `queries=300`, `k=10`, `ef=40`):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | `foreign_rows` | `plan` | 
| ----- | ----- | ----- | ----- | ----- | ----- | ----- | 
| 1 (9.781%) | `post-filter` | 0.40 | 0.3783 | 1.45 | 0 | HNSW index scan | 
| 1 (9.781%) | `iterative-strict` | 1.00 | 0.9297 | 2.13 | 0 | HNSW index scan | 
| 1 (9.781%) | `iterative-relaxed` | 1.00 | 0.9383 | 1.95 | 0 | HNSW index scan | 
| 1 (9.781%) | `exact-btree` | 1.00 | 1.0000 | 9.58 | 0 | btree bitmap + sort | 
| 1 (9.781%) | `rls` | 0.40 | 0.3783 | 3.52 | 0 | HNSW index scan | 
| 1 (9.781%) | `rls-iterative` | 1.00 | 0.9297 | 5.86 | 0 | HNSW index scan | 
| 1 (9.781%) | `qdrant` | 1.00 | 0.9833 | 4.31 | 0 | qdrant filtered HNSW (17605 pts) | 
| 18 (1.036%) | `post-filter` | 0.04 | 0.0437 | 1.56 | 0 | HNSW index scan | 
| 18 (1.036%) | `iterative-strict` | 1.00 | 0.9063 | 23.07 | 0 | HNSW index scan | 
| 18 (1.036%) | `iterative-relaxed` | 1.00 | 0.9577 | 6.14 | 0 | HNSW index scan | 
| 18 (1.036%) | `exact-btree` | 1.00 | 1.0000 | 2.89 | 0 | btree bitmap + sort | 
| 18 (1.036%) | `rls` | 0.04 | 0.0437 | 3.92 | 0 | HNSW index scan | 
| 18 (1.036%) | `rls-iterative` | 1.00 | 0.9063 | 24.05 | 0 | HNSW index scan | 
| 18 (1.036%) | `qdrant` | 1.00 | 1.0000 | 3.47 | 0 | qdrant payload-index scan (exact, 1864 pts) | 
| 95 (0.199%) | `post-filter` | 1.00 | 1.0000 | 1.89 | 0 | btree bitmap + sort | 
| 95 (0.199%) | `iterative-strict` | 1.00 | 1.0000 | 2.95 | 0 | btree bitmap + sort | 
| 95 (0.199%) | `iterative-relaxed` | 1.00 | 1.0000 | 1.39 | 0 | btree bitmap + sort | 
| 95 (0.199%) | `exact-btree` | 1.00 | 1.0000 | 1.56 | 0 | btree bitmap + sort | 
| 95 (0.199%) | `rls` | 1.00 | 1.0000 | 5.22 | 0 | btree bitmap + sort | 
| 95 (0.199%) | `rls-iterative` | 1.00 | 1.0000 | 5.15 | 0 | btree bitmap + sort | 
| 95 (0.199%) | `qdrant` | 1.00 | 1.0000 | 3.82 | 0 | qdrant payload-index scan (exact, 358 pts) | 

* **C1.** Fill kỳ vọng tính tay (`ef_search` × tỉ lệ chi nhánh) so với số đo, và vì sao kiểm thử "0 dòng lạ" chưa đủ: Với `ef_search = 40` và `k = 10`, chi nhánh 1 (`9.781%`) kỳ vọng $40 \times 0.09781 = 3.91$ dòng (`fill ≈ 0.39`, đo được `0.40`); chi nhánh 18 (`1.036%`) kỳ vọng $40 \times 0.01036 = 0.41$ dòng (`fill ≈ 0.04`, đo được `0.04`). Cả hai đều có `leak = 0`, nên bài test chỉ kiểm tra `foreign_rows = 0` sẽ báo đạt dù màn hình giao dịch viên chỉ thấy 0–4 dòng thay vì 10 dòng yêu cầu, làm sụt giảm nghiêm trọng `recall` (`0.0437–0.3783`).

* **C2.** Đường planner chọn ở chi nhánh nhỏ nhất, chi phí exact-btree ở chi nhánh 10%, luật chọn đường theo kích thước chi nhánh: Ở chi nhánh nhỏ nhất (`95`, `0.199%`), Postgres chuyển sang `btree bitmap + sort` ở mọi chế độ (`fill = 1.00`, `recall = 1.0000`, `p99 = 1.39–5.22` ms). Ở chi nhánh \~10% (`1`, `9.781%`), `exact-btree` tốn `p99 = 9.58` ms (gấp \~4,5 lần `iterative-strict` `2.13` ms). Luật chọn đường: chi nhánh rất nhỏ (< \~1%) dùng `btree bitmap + sort` (exact); chi nhánh vừa và lớn (≥ \~1%) dùng HNSW kết hợp `iterative-relaxed` (hoặc `rls-iterative`).

* **C3.** `iterative-strict` so với `iterative-relaxed`, và vì sao phải sắp xếp lại bên ngoài: Ở chi nhánh 18 (`1.036%`), `iterative-strict` có `p99 = 23.07` ms và `recall = 0.9063`; trong khi `iterative-relaxed` chỉ tốn `p99 = 6.14` ms (nhanh hơn \~3,8 lần) và đạt `recall = 0.9577` cao hơn. Lý do phải sắp xếp lại bên ngoài: `iterative-relaxed` nới lỏng thứ tự duyệt đồ thị HNSW để thu thập đủ `k` ứng viên thỏa mãn điều kiện lọc nhanh hơn, nên danh sách trả về không đảm bảo đúng thứ tự khoảng cách tuyệt đối và cần re-rank/sort lại theo khoảng cách thực ở lớp ngoài trước khi cắt top-`k`.

* **C4.** Kết quả `leak` (`results/leak-20261207-173952.json`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa | 
| ----- | ----- | ----- | ----- | 
| `analyst + SET LOCAL branch` | 1864 | 0 | Đường an toàn | 
| `analyst, quên đặt branch` | 0 | 0 | Fail-closed: không có ngữ cảnh -> 0 dòng | 
| `pool: request trước SET (session), request sau quên` | 17605 | 17605 | Rò chéo chi nhánh: ngữ cảnh của request trước còn trên connection | 
| `view của superuser (security_invoker=false)` | 180000 | 178136 | View chạy bằng quyền owner -> bỏ qua RLS | 
| `view security_invoker=true` | 1864 | 0 | Sửa: view chạy bằng quyền người gọi | 
| `hàm SECURITY DEFINER (top-k)` | 10 | 8 | Hàm chạy bằng quyền owner -> top-k toàn ngân hàng | 
| `hàm SECURITY INVOKER (top-k)` | 2 | 0 | Sửa: mặc định INVOKER | 
| `role BYPASSRLS (etl_job)` | 180000 | 178136 | Đúng thiết kế cho ETL, nhưng phải nằm trong danh sách audit | 

Cách sửa và kiểm thử CI cho 4 đường lách: (1) *Pool rò session:* luôn dùng `SET LOCAL` trong transaction và `DISCARD ALL` khi trả kết nối; CI test chạy 2 request liên tiếp trên cùng connection và assert request sau không set branch trả về `0` dòng. (2) *View superuser:* khai báo `WITH (security_invoker = true)`; CI test truy vấn view dưới role `analyst` và assert `foreign_rows = 0`. (3) *Hàm `SECURITY DEFINER`:* mặc định dùng `SECURITY INVOKER`; CI test kiểm tra `pg_proc.prosecdef = false` hoặc gọi hàm assert `foreign_rows = 0`. (4) *Role `BYPASSRLS`:* chỉ cấp cho ETL, không cấp cho role ứng dụng và audit định kỳ; CI test truy vấn `pg_roles` assert không có role ứng dụng nào có `rolbypassrls = true`.

* **C5.** Cơ chế bắt buộc filter `branch_id` cho Qdrant và cái giá của nó: Ứng dụng/API Gateway phải bắt buộc chèn payload filter `branch_id` (lấy từ token xác thực) vào mọi truy vấn Qdrant, kết hợp payload index trên `branch_id`. Khi tập con nhỏ hơn `full_scan_threshold` (\~2 560 vectors), Qdrant chuyển từ `filtered HNSW` (chi nhánh 1: `17605` điểm, `p99 = 4.31` ms) sang `payload-index scan (exact)` (chi nhánh 18: `1864` điểm, `p99 = 3.47` ms; chi nhánh 95: `358` điểm, `p99 = 3.82` ms), đảm bảo `fill = 1.00` và `recall = 1.0000`, nhưng đánh đổi bằng việc phụ thuộc hoàn toàn vào kỷ luật code ứng dụng (dễ rò nếu quên gắn filter) và chi phí duy trì payload index.

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất (`results/leaderboard.csv`) và `results/race-*.json` tương ứng: `team=2A202603500`, `engine=qd-int8`, `params=ef=64`, `qps=2064.7`, `p99_ms=17.31`, `recall=0.9558`, `ghosts=0`, `slo_met=true`, `score=2064.7` (đạt cả 6 điều kiện SLO).

`insert_lag_p99_s`: `0.112` · `erasure_lag_p99_s`: `0.098` · `write_ratio`: `0.996` (99.6%)

Năm câu giải thích, mỗi câu dẫn số đo Phần A–C:

1. Chọn `qd-int8` thay vì `pg-hnsw` hay `pg-vchordrq` vì ở Phần B1 (`results/sweep.csv`, `results/pareto.png`), `qd-int8` đạt đường Pareto cao nhất: tại `ef=64` đạt `recall=0.9547` và `2260.4` QPS (`c=8`), trong khi `pg-hnsw` (`ef_search=40`) chỉ đạt `2064.4` QPS và `pg-vchordrq` (`probes=20`) đạt `1369.8` QPS.

2. Cấu hình `ef=64` tạo biên an toàn lớn cho `recall` (`0.9547` ở B1 và `0.9558` khi race), giúp vượt xa ngưỡng SLO `>= 0.90` ngay cả khi có biến động dữ liệu do churn (ở `churn-qd-int8-20261207-174936.json`, `recall_after_churn = 0.9565`).

3. Dù `conc=16` khi race cao gấp đôi điểm đầu gối `conc=8` của `pg-hnsw` ở Phần A3 (`results/ramp.csv`, nơi `pg-hnsw` có `p99=15.29` ms ở `conc=16`), `qd-int8` (`ef=64`) vẫn giữ được `p99_ms = 17.31` ms (dưới ngưỡng `25` ms của Phần A1) nhờ nén int8 giảm băng thông bộ nhớ (`mem_mb = 426.4` MB).

4. Trong điều kiện ghi đồng thời (+50 insert/s và 4 customer erased/s), cơ chế cập nhật segment của Qdrant giữ `insert_lag_p99_s = 0.112` s và `erasure_lag_p99_s = 0.098` s (thấp hơn nhiều so với ngưỡng `2` s), đồng thời đảm bảo `ghosts = 0` và `write_ratio = 0.996` (>= 95%), đáp ứng luật độ tươi ở Phần B3d.

5. Về lọc chi nhánh ở Phần C5 (`results/branch.csv`), `qd-int8` tự động dùng `filtered HNSW` cho chi nhánh lớn (`p99 = 4.31` ms) và `payload-index scan` cho chi nhánh nhỏ (`p99 = 3.47–3.82` ms), giữ `fill = 1.00` mà không bị tụt `fill` như `post-filter` của Postgres ở Phần C1 (`0.04–0.40`).

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

Lựa chọn: **Qdrant tách riêng (`qd-int8`, `ef=64`) kết hợp Postgres làm hệ thống lưu trữ giao dịch gốc (Source of Truth)**.

1. **Số đo:** Tại tải giờ cao điểm (`conc=16`, có ghi/xóa đồng thời trong `results/leaderboard.csv`), `qd-int8` (`ef=64`) đạt `2064.7` QPS, `p99 = 17.31` ms (đạt SLO `≤ 25` ms trong ngân sách 100 ms), `recall = 0.9558` (đạt `≥ 0.90`), `ghosts = 0`. Trên tập gian lận PaySim (`results/fraud.csv`), ANN giữ `catch@1%` quanh `0.878–0.891` với `p99 < 2` ms. Với lọc chi nhánh 1% (`results/branch.csv`), Qdrant đạt `fill = 1.00` và `p99 = 3.47` ms.

2. **Cô lập chi nhánh:** Do Qdrant không có RLS ở tầng DB, lớp API Gateway/dịch vụ tra cứu bắt buộc trích xuất `branch_id` từ token xác thực đã ký và chèn payload filter `branch_id` vào mọi truy vấn, kết hợp payload index trên `branch_id`. *Rủi ro còn lại:* phụ thuộc vào kỷ luật code ứng dụng (nếu một endpoint mới quên gắn filter sẽ gây rò chéo chi nhánh). Biện pháp giảm thiểu: đóng gói client Qdrant thành thư viện dùng chung bắt buộc tham số `branch_id` và chạy kiểm thử tích hợp (CI) kiểm tra `foreign_rows = 0` trước khi triển khai.

3. **Dữ liệu nhạy cảm và quyền xoá:** Theo **Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15** và **Nghị định 356/2025/NĐ-CP** (Điều 4 khoản 1 điểm k), thông tin thẻ và lịch sử giao dịch là *dữ liệu nhạy cảm*; embedding tính từ giao dịch khách hàng vẫn có khả năng liên kết/giúp xác định khách hàng (không mặc định là dữ liệu đã khử nhận dạng theo Điều 2 khoản 1 Luật 91). Quyền xóa thực hiện theo Điều 4 khoản 1 điểm d và Điều 14 Luật 91 (thời hạn phản hồi 02 ngày làm việc, thực hiện trong 20 ngày theo Điều 5 khoản 4 NĐ 356), ngoại trừ các trường hợp phòng chống tội phạm/gian lận theo Điều 19 khoản 1 điểm b Luật 91 (khi đó phải thông báo cho chủ thể theo Điều 14 khoản 5). Về kỹ thuật, khi có lệnh xóa hợp lệ theo `customer_id`, hệ thống gọi API xóa điểm trên Qdrant theo filter `customer_id` với `erasure_lag_p99_s = 0.098` s (`ghosts = 0`), kết hợp cơ chế optimizer/merge segment của Qdrant (`maintenance_s = 0.27` s) để loại bỏ hoàn toàn vector khỏi bộ nhớ và đĩa, chặn khôi phục trái phép theo Điều 14 khoản 3 Luật 91.

4. **Vận hành theo TT 09/2020:** Hệ thống tra cứu nằm trong luồng phê duyệt thẻ 24/7 nên xếp tối thiểu **cấp độ 3** theo Điều 5 khoản 4 điểm c Thông tư 09/2020/TT-NHNN (hoặc cấp độ 4 nếu phục vụ từ 10 triệu khách hàng trở lên). Dữ liệu vector giao dịch thuộc *thông tin cá nhân/bí mật* (Điều 4), bắt buộc mã hóa khi lưu trữ và truyền tải (Điều 8 khoản 3). Vì triển khai Qdrant là một hệ thống thứ hai tách khỏi Postgres, ngân hàng phải bổ sung đầy đủ quy trình cho Qdrant: tách biệt môi trường prod/dev (Điều 20), sao lưu tự động 24h và đưa ra nơi khác chậm nhất ngày làm việc kế tiếp (Điều 22), lưu log tập trung 3 tháng trực tuyến / 1 năm sao lưu và không cho admin sửa log (Điều 26), tài khoản dịch vụ gắn trách nhiệm cá nhân và phân quyền tối thiểu (Điều 28, 30), cùng phương án dự phòng thảm họa khôi phục trong 4 giờ (Điều 49–52).

5. **Rollback:** Nếu Qdrant gặp sự cố hoặc suy giảm chất lượng, API Gateway chuyển cờ cấu hình (feature flag) để định tuyến truy vấn tra cứu về lại `pg-hnsw` trên Postgres (hoặc tạm thời bỏ qua bước tra vector và dùng mô hình chấm điểm chính), thời gian rollback **< 1 phút** (Điều 41 TT 09/2020).

6. **Giới hạn của bằng chứng:** Số đo thực hiện trên máy đơn 12 lõi, tập dữ liệu 95.000–180.000 dòng (nhỏ hơn quy mô 100 triệu giao dịch thực tế), chưa đo kiểm thực nghiệm `halfvec` và chưa kiểm tra các văn bản sửa đổi bổ sung (nếu có) sau năm 2020 của Thông tư 09/2020/TT-NHNN.

## Ghi chú dùng AI

Công cụ đã dùng: Gemini. Dùng vào việc: tổng hợp bảng số liệu từ log/CSV, kiểm tra tính toán định luật Little, cấu trúc lại lập luận cho Phần A–E. Phần tự kiểm lại bằng số đo: trực tiếp chạy toàn bộ các lệnh `lab.py` (`ramp`, `build`, `sweep`, `fraud`, `branch`, `leak`, `churn`, `race`, `leaderboard`) trên máy cá nhân và đối chiếu từng con số trong `results/` trước khi đưa vào báo cáo.