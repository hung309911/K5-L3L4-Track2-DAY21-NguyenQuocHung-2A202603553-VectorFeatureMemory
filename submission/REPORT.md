# Báo cáo Lab 21 — Tra giao dịch tương tự trong luồng phê duyệt thẻ

**Nguyễn Quốc Hưng** · **2A202603553** · Mã đua `hv2A202603553`

Máy đo dùng Windows, AMD Ryzen 7 4800H, 8 lõi vật lý, 16 luồng và khoảng 16 GB RAM. Docker Desktop chạy `compose.yaml`, ghim 4 CPU logic mỗi engine. Python 3.13.17 dùng Psycopg ở chế độ Python vì Windows chặn extension nhị phân. A, B3 và C dùng libpq 15.1, sweep PostgreSQL ở B1 dùng libpq 18.7. Các phép đo giữ nguyên mã lab.

## Phần A. Ngân sách SLO

**A1.** Ngân sách thiết kế cho một giao dịch, từ tổng 100 ms của đề.

| Bước | ms | Cơ sở phân bổ |
|---|---:|---|
| Mạng, tiếp nhận và phản hồi | 20 | Cả hai chiều và giải mã yêu cầu |
| Lấy feature và tạo vector | 15 | Đọc thuộc tính trước giao dịch |
| Tra vector | 25 | Tìm top-k và lấy nhãn |
| Chấm điểm | 15 | Tính điểm model và điểm từ hàng xóm |
| Rule engine và quyết định | 10 | Áp chính sách, hạn mức và kết quả model |
| Ghi sự kiện phê duyệt | 5 | Xác nhận ghi vào luồng xử lý |
| Dự phòng | 10 | Hàng đợi và biến động giữa các tầng |

p99 kiểm soát đuôi độ trễ của luồng đồng bộ. Trung bình có thể thấp ngay cả khi nhiều giao dịch chậm đến mức hết hạn. Các khoản trên là mục tiêu thiết kế. Cần đo p99 toàn luồng vì phân vị của các bước phụ thuộc nhau và không cộng trực tiếp.

**A2.** Exact kNN PaySim trên 70.119 vector 10 chiều có p50 **18,702 ms**, p99 **31,832 ms**, catch@1% **0,8915**. Ở quy mô này exact đã vượt 25 ms, nên cần ANN hoặc giảm số vector phải quét. Nếu chi phí quét tăng gần tuyến tính, ngưỡng 25 ms tương ứng khoảng `70.119 × 25 / 31,832 ≈ 55.000` hàng. Tỉ lệ này chỉ là ngoại suy, phụ thuộc bộ nhớ đệm, phần chi phí cố định và truy cập đĩa. [fraud.csv, dòng exact](../results/fraud.csv)

**A3.** Đầu gối của ramp nằm quanh **8 client**. Từ 8 lên 16, QPS chỉ tăng 977,0 → 992,3, còn p99 tăng 19,98 → 44,59 ms. Mức 4 và 8 client cho `838,6 × 4,77 / 1000 ≈ 4,00` và `977 × 8,19 / 1000 ≈ 8,00`, phù hợp Little với closed loop. Mức nhanh nhất có p99 ≤ 25 ms là 977 QPS ở 8 client. Nếu mỗi giao dịch tra một lần và tải được chia đều, cần ít nhất `ceil(2000 / 977) = 3` replica. Cần kiểm tra lại dưới lưu lượng đến độc lập và khi một replica mất kết nối. [ramp.csv](../results/ramp.csv) · [ramp.png](../results/ramp.png)

## Phần B. Index và đánh đổi

**B1.** Các điểm đạt recall ≥ 0,90 có QPS cao nhất trong mỗi sweep 8 client, với `errors=0`.

| Engine | Build (s) | Dung lượng (MB) | RAM (MB) | Tham số search | Recall@10 | QPS | p99 (ms) |
|---|---:|---:|---:|---|---:|---:|---:|
| pg-hnsw | 114,7 | 371,1 | 888,8 | ef_search=20 | 0,9074 | 2291,5 | 6,64 |
| pg-vchordrq | 12,4 | 394,4 | 995,5 | probes=10 | 0,9080 | 1558,2 | 11,27 |
| qd-int8 | 47,2 | 402,0 | 493,0 | ef=32 | 0,9019 | 1150,1 | 14,04 |

Ba engine dùng `--opt` mặc định. Dung lượng Postgres là dung lượng index, còn Qdrant báo dung lượng collection. VectorChord dựng nhanh khoảng **9,25 lần** theo `build_s`. Ở recall xấp xỉ 0,91, QPS của VectorChord giảm khoảng **32%** và p99 tăng 6,64 → 11,27 ms so với HNSW. VectorChord phân cụm và dùng mã RaBitQ để sàng ứng viên trước khi tính lại, nên số cụm cần quét tác động trực tiếp đến chi phí. Ví dụ tăng `probes` từ 10 lên 20 đưa recall lên 0,9554 với 1179,9 QPS. Halfvec và IVF-PQ là phép đo mở rộng. [sweep.csv](../results/sweep.csv) · [pareto.png](../results/pareto.png)

**B2.** Ba lượt chạy lại `qd-int8, ef=64` cho **1057,0 / 1061,0 / 1097,2 QPS** và cùng recall **0,9537**. Biên QPS là **40,2** so với trung bình **1071,7**, khoảng **3,75%**. Chênh lệch nhỏ hơn biên này cần thêm lượt đo. Hai điểm Qdrant `ef=16` và `128` có lỗi client trong CSV, nên không dùng làm căn cứ chọn điểm vận hành. [sweep.csv](../results/sweep.csv)

**B3.** Các dòng PaySim dưới đây cùng dùng split theo thời gian. Hai dòng của mỗi cấu hình HNSW ở `ef_search=5` là hai lần dựng đồ thị.

| Index | Tham số | Recall@10 | Fill | Catch@1% | AUC | p99 (ms) |
|---|---|---:|---:|---:|---:|---:|
| Exact | Không ANN | 1,0000 | 1,0000 | 0,8915 | 0,9796 | 31,832 |
| HNSW m=16 | ef=5, lượt 1 | 0,4904 | 0,5006 | 0,8955 | 0,9681 | 2,998 |
| HNSW m=16 | ef=5, lượt 2 | 0,4934 | 0,5006 | 0,8946 | 0,9684 | 2,939 |
| HNSW m=16 | ef=40, lượt 2 | 0,9809 | 1,0000 | 0,8915 | 0,9796 | 3,205 |
| HNSW m=4 | ef=5, lượt 1 | 0,4496 | 0,5006 | 0,8745 | 0,9632 | 2,821 |
| HNSW m=4 | ef=5, lượt 2 | 0,4259 | 0,5002 | 0,8478 | 0,9586 | 2,085 |
| HNSW m=4 | ef=40, lượt 2 | 0,8270 | 1,0000 | 0,8716 | 0,9729 | 2,134 |
| IVFFlat | probes=1 | 0,8814 | 0,9996 | 0,8864 | 0,9768 | 1,930 |
| IVFFlat | probes=4 | 0,9987 | 1,0000 | 0,8915 | 0,9796 | 2,500 |

- **B3a.** `ef_search=5` với `k=10` làm fill còn khoảng một nửa. Truy vấn vẫn thành công với danh sách ngắn. Theo dõi `returned_k/requested_k` và tỉ lệ truy vấn trả dưới k theo chi nhánh.
- **B3b.** So với exact, m=16 ở ef=5 giảm **50,66–50,96 điểm phần trăm** recall, còn catch tăng nhẹ **0,31–0,40 điểm**. Với m=4 ở cùng ef, recall giảm **55,04–57,41 điểm** và catch giảm **1,70–4,37 điểm**. Trọng số nghịch đảo khoảng cách ưu tiên các hàng xóm rất gần. Mất ứng viên xa có thể ít ảnh hưởng điểm, còn đồ thị thưa có thể bỏ qua cả vùng chứa hàng xóm có trọng số cao. Khoảng dao động catch của m=4 là **2,67 điểm**, vì vậy cần phân biệt biến thiên theo lần dựng với hiệu ứng của tham số. Giữ cả SLO recall và chỉ tiêu catch tại FPR cố định.
- **B3c.** HNSW m=16, ef=40, lượt 2 giảm p99 từ 31,832 xuống 3,205 ms với cùng catch@1% đo được. Nhân tuyến tính p99 exact lên 100 triệu hàng cho khoảng **45 giây**. Đây là ngoại suy minh họa chi phí quét, cần đo riêng ở quy mô lớn.
- **B3d.** Thống kê `bank-prepare` cho thấy tỷ lệ gian lận PaySim tăng về cuối kỳ. Khi phân bố thay đổi, hàng xóm lịch sử có thể mất tính đại diện. Theo dõi catch theo tuần và bổ sung ca đã xác nhận trong SLO độ tươi. Hướng và độ lớn của thay đổi catch cần đo trên tập cửa sổ thời gian.

Số đo nghiệp vụ nằm trong [fraud.csv](../results/fraud.csv).

## Phần C. Lọc theo chi nhánh và RLS

Mỗi ô là **fill / recall / p99 ms**. Cả 21 dòng có `foreign_rows=0`. [branch.csv](../results/branch.csv)

| Chế độ | CN 1 · 9,78% | CN 18 · 1,04% | CN 95 · 0,20% |
|---|---|---|---|
| post-filter | 0,387 / 0,3577 / 2,090 | 0,050 / 0,0460 / 1,895 | 1 / 1 / 2,518 |
| iterative-strict | 1 / 0,8807 / 4,503 | 1 / 0,8657 / 37,060 | 1 / 1 / 2,275 |
| iterative-relaxed | 1 / 0,8920 / 2,571 | 1 / 0,9120 / 7,344 | 1 / 1 / 2,177 |
| exact-btree | 1 / 1 / 12,932 | 1 / 1 / 4,465 | 1 / 1 / 3,121 |
| rls | 0,387 / 0,3577 / 7,541 | 0,050 / 0,0460 / 7,887 | 1 / 1 / 8,522 |
| rls-iterative | 1 / 0,8807 / 9,176 | 1 / 0,8657 / 45,327 | 1 / 1 / 8,002 |
| qdrant | 1 / 1 / 5,794 | 1 / 1 / 5,553 | 1 / 1 / 4,077 |

**C1.** Với k=10 và ef=40, mô hình ứng viên phân bố đều cho fill kỳ vọng gần `min(1, 40 × share / 10)`. Ba mức là **0,391 / 0,042 / 0,008**. Hai chi nhánh đầu đo được **0,387 / 0,050** cho cả post-filter và RLS. Ở chi nhánh nhỏ nhất planner chuyển sang btree nên fill là 1. Tại CN 18 giao diện chỉ có trung bình 0,5 hàng xóm mỗi truy vấn. Kiểm thử cách ly cần kiểm thêm số lượng và chất lượng kết quả để bắt tình trạng truy vấn trả rỗng.

**C2–C3.** CN 95 dùng bitmap btree rồi sắp xếp khoảng cách trên tập đã lọc, cho recall 1. CN 1 exact-btree p99 **12,932 ms**. Nên ưu tiên exact khi số hàng của chi nhánh nhỏ, rồi chuyển sang ANN có quét tiếp khi phép đo cho thấy chi phí exact tiến gần ngân sách. Ở CN 18, relaxed có recall **0,9120** và p99 **7,344 ms**, strict có **0,8657** và **37,060 ms**. Đây là một lượt 300 truy vấn mỗi chế độ. Relaxed có thể trả ứng viên ngoài thứ tự khoảng cách, nên cần sắp xếp lại ở ngoài CTE materialized trước khi dùng thứ tự kết quả.

**C4.** Tám phép thử đều khớp kỳ vọng của lab. Các tình huống mô phỏng cấu hình yếu minh họa lý do cần kiểm tra quyền và ngữ cảnh. [Kết quả leak](../results/leak-20261207-233121.json)

| Phép thử | Dòng thấy | Dòng chi nhánh khác | Ý nghĩa |
|---|---:|---:|---|
| Analyst có ngữ cảnh giao dịch | 1.864 | 0 | RLS lọc đúng |
| Analyst thiếu ngữ cảnh | 0 | 0 | Fail closed |
| Pool giữ ngữ cảnh | 17.605 | 17.605 | Ngữ cảnh phiên còn sót |
| View theo quyền owner | 180.000 | 178.136 | Quyền owner vượt phạm vi phục vụ |
| View theo quyền invoker | 1.864 | 0 | Kế thừa quyền người gọi |
| Hàm theo quyền definer | 10 | 8 | Quyền hàm mở rộng phạm vi truy vấn |
| Hàm theo quyền invoker | 2 | 0 | Kế thừa quyền người gọi |
| Role ETL có BYPASSRLS | 180.000 | 178.136 | Tách đặc quyền ETL khỏi role phục vụ |

- **Pool:** thiết lập branch trong transaction theo danh tính xác thực và reset khi trả connection. CI dùng một connection cho hai danh tính liên tiếp, kiểm mỗi request chỉ thấy dữ liệu của mình và thiếu ngữ cảnh trả rỗng.
- **View:** dùng quyền invoker cho view phục vụ. CI đọc qua view bằng role analyst và kiểm cả dữ liệu đúng chi nhánh lẫn số dòng ngoài phạm vi bằng 0.
- **Hàm:** dùng quyền invoker và cấp quyền thực thi tối thiểu. CI gọi hàm top-k bằng fixture khác chi nhánh, kiểm số dòng ngoài phạm vi bằng 0.
- **Role đặc quyền:** tách tài khoản ETL, cấm kế thừa hoặc chuyển role từ principal phục vụ. CI đối chiếu role và membership thực tế với danh sách quyền đã duyệt.

**C5.** Qdrant báo payload-index scan exact cho **1.864** và **358** điểm ở CN 18 và 95, còn CN 1 đi filtered HNSW với **17.605** điểm. Ngưỡng báo cáo khoảng **2.560** vector. Gateway phải lấy branch từ claim đã xác thực, bắt buộc chèn filter và từ chối request thiếu claim. Chỉ gateway truy cập được Qdrant. Đổi lại cần thêm một lớp triển khai, một bước kiểm tra ở đường đồng bộ và cơ chế kiểm thử mọi endpoint. [branch.csv](../results/branch.csv)

## Phần D. Cuộc đua giờ cao điểm

Cấu hình gửi chấm lại là `qd-int8`, build mặc định, `ef=64`, team `hv2A202603553`. Lượt chính thức có **1430,9 QPS**, p99 **20,94 ms**, recall **0,9509**, **0 ghost** và **0 lỗi**. `insert_lag_p99_s` **0,112**, `erasure_lag_p99_s` **0,097** và `write_ratio` **0,996**. Cả sáu điều kiện đều đạt, với `score=1430,9`. [leaderboard.csv](../results/leaderboard.csv) · [JSON lượt race](../results/race-hv2A202603553-qd-int8-20261207-233803.json)

1. Ramp HNSW ở 16 client có p99 **44,59 ms**, nên phải dùng số đo dưới tải hỗn hợp để kiểm ngân sách. [ramp.csv](../results/ramp.csv)
2. Với Qdrant, `ef=32` chỉ đạt recall **0,9019**, sát giới hạn của race. [sweep.csv](../results/sweep.csv)
3. `ef=64` đạt recall **0,9537** qua ba lượt đo lại, cho thêm khoảng đệm về chất lượng hàng xóm. [sweep.csv](../results/sweep.csv)
4. PaySim cho thấy hai build có thể lệch cả recall lẫn catch, nên cần giữ chỉ tiêu nghiệp vụ độc lập với kết quả race. [fraud.csv](../results/fraud.csv)
5. Qdrant có fill **1,00** ở chi nhánh khoảng 1% trong Phần C. Khi triển khai vẫn cần gateway bắt buộc filter vì race đo trên tập không có phân quyền chi nhánh. [branch.csv](../results/branch.csv)

## Phần E. Memo kiến trúc gửi hội đồng rủi ro

**Đề xuất.** Thử nghiệm Qdrant int8 tách riêng, PostgreSQL giữ lineage và nguồn giao dịch. Ở sweep, Qdrant `ef=64` đạt **1097,2 QPS**, recall **0,9537**, p99 **14,20 ms** ở lượt đo lại cuối. Race hỗn hợp đạt **1430,9 QPS**, p99 **20,94 ms** và recall **0,9509**. Ở CN khoảng 1%, Qdrant đạt fill **1,00**, p99 **5,553 ms**. Baseline nghiệp vụ PaySim HNSW đạt catch@1% **0,8915**. Cần đo catch trực tiếp trên pipeline Qdrant trước khi dùng điểm để ra quyết định. [sweep.csv](../results/sweep.csv) · [branch.csv](../results/branch.csv) · [fraud.csv](../results/fraud.csv)

**Cô lập.** Gateway xác minh danh tính và có filter bắt buộc do máy chủ tạo. PostgreSQL giới hạn quyền theo RLS cho đường tra cứu có SQL. Phần C thử pool, view, hàm và role ETL. Giới hạn truy cập trực tiếp, kiểm claim và đối soát lineage khi đồng bộ.

**Xóa và lưu giữ.** Vector vẫn liên kết được với giao dịch qua lineage nên xử lý như dữ liệu nhạy cảm theo NĐ 356 Điều 4 khoản 1 điểm k và khoản 2. Luật 91 Điều 4 khoản 1 điểm d và Điều 14 đặt quyền yêu cầu xóa và yêu cầu xóa an toàn. Tra lineage qua `customer_id`, thu hồi khỏi đường phục vụ, xóa bản sao, xác minh 0 ghost và ghi nhận hoàn tất. Erasure p99 trong race **0,097 s** thuộc bước phục vụ, trong khi mốc **20 ngày** ở NĐ 356 Điều 5 khoản 4 bao gồm cả quy trình. VACUUM và optimizer dọn vật lý theo vòng đời riêng. Cần kiểm soát snapshot, backup và khóa mã hóa để ngăn khôi phục trái phép. Khi pháp chế xác nhận ngoại lệ Điều 14 khoản 2 và Điều 19, cách ly hồ sơ phải giữ trong kho hạn chế quyền và đưa vector ra khỏi index phục vụ. [Luật 91/2025/QH15](https://vanban.chinhphu.vn/?docid=214590&pageid=27160) · [Nghị định 356/2025/NĐ-CP](https://vanban.chinhphu.vn/?docid=216387&pageid=27160)

**Vận hành.** Giả định luồng thẻ phục vụ 24/7, đề xuất ít nhất cấp 3 theo Điều 5 khoản 4 điểm c TT 09/2020. Rà điều kiện cấp 4 nếu quy mô đạt ngưỡng Điều 5 khoản 5. Xếp vector có liên kết giao dịch vào thông tin cá nhân theo Điều 4 khoản 3 và thông tin hạn chế tiếp cận theo chính sách nội bộ. Mã hóa lúc lưu và kiểm soát thất thoát theo Điều 8. Bổ sung backup tự động, bản sao ngoài site và thử khôi phục theo Điều 22, log tập trung theo Điều 26, chủ sở hữu tài khoản dịch vụ và quản trị qua máy trung gian theo Điều 28. Qdrant cần quy trình khôi phục, giám sát và phê duyệt thay đổi riêng. Điều 25 đã bị bãi bỏ theo khoản 6 Điều 22 TT 50/2024. [TT 09/2020/TT-NHNN](https://vbpl.moj.gov.vn/nganhangnhanuoc/Pages/vbpq-van-ban-goc.aspx?ItemID=144532) · [Quyết định 157/QĐ-NHNN](https://congbao.chinhphu.vn/tai-ve-van-ban-so-157-qd-nhnn-44118-54775?format=pdf#page=73)

**Rollback.** Duy trì index cũ đồng bộ dữ liệu và chuyển tuyến bằng cờ cấu hình khi catch giảm. Mục tiêu chuyển trong dưới một phút là mục tiêu thiết kế, cần diễn tập trước production. PaySim là mô phỏng, Cohere là proxy. Closed loop có thể làm nhẹ đuôi độ trễ, và 100K vector vừa RAM khác quy mô thật.

## Ghi chú dùng AI

Codex hỗ trợ cài đặt, chẩn đoán lỗi Windows, chạy nguyên lệnh lab, đối chiếu các tệp kết quả và soạn bản dự thảo báo cáo. Số đo được trích từ CSV/JSON sinh trên máy đo; các phép tính và giả định kiến trúc được ghi riêng tại chỗ dùng. Các lượt đo, cấu hình và điều kiện SLO được đối chiếu với `labkit`, `leaderboard.csv` và JSON lượt race.
