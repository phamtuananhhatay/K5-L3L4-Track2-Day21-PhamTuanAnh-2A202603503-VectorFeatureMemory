# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

**Học viên:** Phạm Tuấn Anh · **MSSV:** 2A202603503 · **Mã:** hv2A202603503.
**Máy:** AMD Ryzen 5 5500U, 6 lõi vật lý/12 luồng logic, RAM hệ thống báo 15.34 GiB; Windows 11 Home Single Language, Ubuntu WSL, Python 3.12.3; `compose.yaml`, mỗi engine 4 CPU logic và 3 GiB RAM. Phần cứng đọc bằng Windows CIM; thông số WSL/Docker kiểm bằng `check_setup.py`.

**Quy ước:** dấu chấm là dấu thập phân. Số thực nghiệm dẫn tệp kết quả; phép tính, ngân sách và phương án vận hành là ước lượng/đề xuất, không phải phép đo production. Bản thảo được hoàn thiện với hỗ trợ AI, khai báo ở cuối.

## Phần A: ngân sách SLO

**A1.** Phân bổ kỹ thuật đề xuất cho luồng nối tiếp; tổng đúng 100 ms:

| Chặng | Ngân sách (ms) | Cơ sở ước lượng |
|---|---:|---|
| Mạng/API Gateway, giải mã message | 15 | Truyền và xử lý request |
| Kiểm tra, lấy tài khoản/hạn mức, tạo feature | 20 | Chuẩn bị đầu vào |
| Tra vector | 25 | SLO thành phần p99 ≤ 25 ms |
| Model và rule engine | 20 | Chấm điểm, quyết định |
| Audit/ghi nhận quyết định | 10 | Ghi bền vững tối thiểu |
| Headroom | 10 | Dao động và hàng đợi |
| **Tổng** | **100** | Cần đo lại toàn luồng để xác nhận |

Mean có thể che đuôi dài do lock, page fault hoặc hàng đợi; p99 phản ánh nhóm chậm ảnh hưởng thanh toán. Nếu 1% tải 2000 TPS vượt ngưỡng, quy mô ảnh hưởng là 20 giao dịch/s, 72000 giao dịch/giờ: đây là minh hoạ, không phải số timeout đo được. Một chặng chậm có thể làm quá hạn toàn luồng; tổng p99 từng chặng không mặc nhiên bằng p99 toàn luồng.

**A2.** Exact PaySim: p50 **14.247 ms**, p99 **17.642 ms**, fill=recall=1 (`results/fraud.csv`, dòng 2). Bộ nhớ khoảng 70119 dòng × 10 chiều, một client. Ở tải đơn này exact đủ ngân sách, chưa bắt buộc ANN; chưa có căn cứ nói exact đáp ứng nhiều client/2000 TPS. Công việc exact tỷ lệ O(Nd); giữ d cố định, ngoại suy tuyến tính đến 25 ms cho `70119×25/17.642≈99400` dòng. Đây không phải ngưỡng production đã đo. 100 triệu dòng cho ngoại suy khoảng 25.2 s; cache, RAM và băng thông có thể làm sai giả định tuyến tính. ANN hữu ích khi quy mô/tải khiến exact không giữ được SLO; quyết định cần đo tại tải đích.

**A3.** Dùng [ramp.csv](../results/ramp.csv), dòng 9–15, và [ramp.png](../results/ramp.png). Lượt đầu dòng 2–8 có lỗi khởi tạo worker nên không dùng suy công suất; riêng dòng conc=2 của lượt đó vẫn có errors=0. Bảy dòng dưới đều errors=0.

| conc | QPS | mean ms | p99 ms | L=X×R | CPU core |
|---:|---:|---:|---:|---:|---:|
| 1 | 340.3 | 2.94 | 4.52 | 1.0 | 0.64 |
| 2 | 738.8 | 2.71 | 4.25 | 2.0 | 1.29 |
| 4 | 1443.8 | 2.77 | 4.68 | 4.0 | 2.67 |
| 8 | 1776.1 | 4.5 | 9.69 | 7.99 | 3.63 |
| 16 | 2265.1 | 7.06 | 18.23 | 15.99 | 3.7 |
| 32 | 1648.0 | 19.43 | 58.85 | 32.02 | 3.69 |
| 64 | 2157.3 | 29.71 | 101.99 | 64.09 | 3.68 |

Dấu hiệu đầu gối xuất hiện khoảng **4→8 client**: tăng gấp đôi client nhưng QPS chỉ tăng từ 1443.8 lên 1776.1, CPU lên 3.63/4 core. Vùng 8–16 đã gần bão hoà; conc=16 là mức lớn nhất đã đo còn p99 ≤ 25 ms, không phải cam kết ổn định. Conc=32/64 vượt ngân sách mà QPS không tăng tương ứng. Little dùng mean: `1443.8×2.77/1000≈4.00`, `2265.1×7.06/1000≈15.99`, khớp conc trong closed loop khi khoảng nghỉ giữa request nhỏ.

Đề xuất tính công suất ở **60% đỉnh đã đo**: `2265.1×0.6=1359.1 QPS/replica`; cần `ceil(2000/1359.1)=2`, cộng một dự phòng N+1 thành **3 replica**. Đây là dự phòng theo throughput, không giả định CPU giảm tuyến tính. Phải kiểm chứng open loop, burst, ghi/xoá, phân tải và failover trước triển khai. Ramp được đo trước khi xử lý nhảy đồng hồ realtime WSL; kết luận công suất là sơ bộ, cần đo lại trên đồng hồ ổn định.

## Phần B: index và đánh đổi

**B1.** Điểm có tham số tìm kiếm nhỏ nhất đã đo đạt recall ≥ 0.90 trong từng engine. Cả ba có `--opt` mặc định (`build` trống); số build/RAM/dung lượng lấy ngay trên dòng sweep, không ghép với build mới.

| Engine | Build s | Dung lượng MB | RAM MB | Search | Recall | QPS, 8 client |
|---|---:|---:|---:|---|---:|---:|
| `pg-hnsw` | 95.1 | 371.1 | 898.7 | `ef_search=20` | 0.9045 | 2753.2 |
| `pg-vchordrq` | 18.5 | 394.4 | 875.2 | `probes=10` | 0.9035 | 1459.8 |
| `qd-int8` | 45.6 | 755.0 | 509.4 | `ef=32` | 0.9083 | 1771.6 |

Nguồn: [sweep.csv](../results/sweep.csv), dòng 3, 14, 19; [pareto.png](../results/pareto.png). VectorChord build nhanh khoảng `95.1/18.5=5.14` lần: IVF/RaBitQ tổ chức cụm và mã nén thay cho xây đồ thị HNSW. Đổi lại ở các điểm trên, QPS 1459.8 so với 2753.2 và p99 13.36 so với 6.15 ms; không quy chênh lệch riêng cho lưu trữ page vì cả hai cùng Postgres. Chưa đo `pg-halfvec`: float16 giảm 50% phần byte vector so với float32, có thể giảm băng thông/cache miss; chưa chứng minh toàn index giảm 50% hay QPS tăng bao nhiêu. `build_s` của Qdrant không gồm `load_s`, nên không đồng nhất với toàn thời gian khởi tạo.

**B2.** Cùng HNSW `ef_search=40`, ba lượt lặp: QPS **1885.4, 2493.9, 1888.6**; recall đều **0.9560** (`sweep.csv`, dòng 8–10). Chênh max–min **608.5 QPS**, bằng 32.3% mức nhỏ nhất. Cùng graph/test giữ kết quả recall, còn lập lịch/cache/tải nền có thể làm thay đổi tốc độ. Không tuyên bố khác biệt đáng tin chỉ từ chênh lệch dưới khoảng 608.5 QPS ở miền tải này; đây là ngưỡng sàng lọc thô, không phải khoảng tin cậy hoặc quy tắc chung cho mọi engine. Các lượt này có trước khi sửa đồng hồ WSL; phải đo lặp trên đồng hồ ổn định trước khi chốt ý nghĩa thống kê của khác biệt QPS/latency.

**B3.** Bảng chọn các mức đại diện; HNSW ghi min–max qua ba build, không phải trung bình. m=16 dùng ef_construction=64, m=4 dùng 16; k=10. Toàn bộ mức search còn lại nằm trong [fraud.csv](../results/fraud.csv).

| Index/search | Recall | Fill | Catch@1% | AUC | p99 ms |
|---|---:|---:|---:|---:|---:|
| Exact | 1.0000 | 1.0000 | 0.8915 | 0.9796 | 17.642 |
| HNSW m=16, ef=5 | 0.4840–0.4916 | 0.5006 | 0.8754–0.8882 | 0.9629–0.9681 | 1.802–1.903 |
| HNSW m=16, ef=40 | 0.9679–0.9822 | 1.0000 | 0.8816–0.8889 | 0.9778–0.9792 | 2.089–2.123 |
| HNSW m=4, ef=5 | 0.3747–0.4180 | 0.5003–0.5005 | 0.7707–0.8303 | 0.9320–0.9530 | 1.838–2.052 |
| HNSW m=4, ef=40 | 0.7256–0.8083 | 1.0000 | 0.8208–0.8789 | 0.9690–0.9734 | 1.874–1.958 |
| IVF lists=265, probes=1 | 0.8750 | 1.0000 | 0.8880 | 0.9770 | 1.926 |
| IVF lists=265, probes=4 | 0.9987 | 1.0000 | 0.8915 | 0.9796 | 2.770 |

Nguồn: exact dòng 2; m=16 dòng 3–7, 12–16, 21–25; m=4 dòng 8–11, 17–20, 26–29; IVFFlat dòng 30–34.

- **B3a:** ef_search=5 cho fill khoảng 0.50 mà không exception: ngân sách ứng viên quá nhỏ so với k; ef_search không phải tổng số đỉnh thăm. Production theo dõi phân phối returned_rows/k và tỷ lệ truy vấn thiếu k, cảnh báo nếu tập đủ điều kiện có ít nhất k dòng nhưng vẫn trả thiếu.
- **B3b:** m=16/ef=5 có recall 0.4840–0.4916 nhưng catch 0.8754–0.8882, gần exact 0.8915. m=4/ef=10..40 có recall cao hơn, 0.7002–0.8083, nhưng catch 0.8018–0.8789 và dao động giữa các build. Điểm trọng số `1/(distance+0.001)` khiến hàng xóm gần có thể chi phối điểm; bỏ hàng xóm quan trọng khác với thiếu hàng xóm ít trọng số. Đây là giả thuyết cơ chế, chưa có truy vết từng hàng xóm. Chọn **cả recall và catch@FPR** làm guardrail: recall kiểm chất lượng truy xuất, catch kiểm tác động nghiệp vụ. Ngưỡng recall lab là 0.90; ngưỡng catch production cần hiệu chuẩn trên dữ liệu/thống kê thật, không suy một số tuyệt đối từ PaySim.
- **B3c:** Exact hiện đủ 25 ms nhưng HNSW giảm p99 xuống khoảng 1.8–2.5 ms ở một client; chưa đo trực tiếp lợi ích CPU/đa client trên PaySim. Ngoại suy 100 triệu dòng theo hệ số 1426.1 cho khoảng 25.2 s exact; đây là lý do cần khảo sát ANN ở quy mô lớn, không phải phép đo 100 triệu dòng.
- **B3d:** Bộ nhớ cũ có thể mất khả năng nhận diện mẫu gian lận mới dù ANN đạt recall=1 trên bộ nhớ đó. Drift theo tuần trong PaySim và độ tươi insert là hai lý do phải theo dõi catch theo thời gian; lab chưa định lượng catch giảm bao nhiêu khi làm cũ dữ liệu.

## Phần C: lọc theo chi nhánh và RLS

Mỗi ô là **fill / recall / p99 ms min–max** của hai lượt, 300 query/lượt, k=10, ef=40. Mọi dòng có foreign_rows=0. [branch.csv](../results/branch.csv): lượt 1 dòng 2–22, lượt 2 dòng 23–43; các số đã làm tròn khi trình bày.

| Chế độ | Chi nhánh 1, 9.78% | Chi nhánh 18, 1.04% | Chi nhánh 95, 0.20% |
|---|---|---|---|
| post-filter | 0.395/0.3517/2.37–2.38 | 0.046/0.0427/2.26–2.27 | 1.000/1.0000/2.41–2.71 |
| strict | 1.000/0.8670/4.13–4.62 | 1.000/0.8493/49.73–50.30 | 1.000/1.0000/2.62–3.70 |
| relaxed | 1.000/0.8753/2.87–3.06 | 1.000/0.9013/8.86–9.00 | 1.000/1.0000/2.92–3.43 |
| exact-btree | 1.000/1.0000/12.92–16.43 | 1.000/1.0000/4.69–4.75 | 1.000/1.0000/2.50–2.62 |
| RLS | 0.395/0.3517/5.03–6.73 | 0.046/0.0427/5.28–6.05 | 1.000/1.0000/5.42–6.11 |
| RLS + strict | 1.000/0.8670/6.17–7.66 | 1.000/0.8493/53.05–54.40 | 1.000/1.0000/5.99–6.06 |
| Qdrant | 1.000/1.0000/4.37–7.19 | 1.000/1.0000/4.04–6.31 | 1.000/1.0000/5.11–6.90 |

**C1.** Ước lượng thô khi thật sự dùng HNSW lọc sau: `fill≈min(1,40×share/10)`. Với share 0.0978/0.0104, kỳ vọng 0.3912/0.0416 gần thực đo 0.395/0.046. Share 0.002 cho 0.008 nhưng thực tế fill=recall=1 vì planner chuyển sang **btree bitmap + sort**. Test foreign_rows=0 đơn độc có thể đạt dù màn hình chỉ có khoảng 0.46 kết quả/truy vấn thay cho 10 tại chi nhánh 18; cần kiểm cả fill/recall.

**C2.** Exact-btree có p99 2.496–2.616 ms tại 358 dòng, 4.693–4.754 ms tại 1864 dòng, 12.921–16.433 ms tại 17605 dòng. Đề xuất ngưỡng khởi đầu **2000 dòng**: dưới ngưỡng ưu tiên exact; trên ngưỡng chỉ ưu tiên ANN có lọc nếu đo đạt recall/SLO, nếu không fallback exact. Đây là chính sách đề xuất từ ba điểm, chưa tối ưu hoá ngưỡng. Chi nhánh lớn hiện relaxed recall=0.8753 < 0.90 nên cần tăng budget/tune rồi đo lại hoặc dùng exact, không chấp nhận chỉ vì fill=1.

**C3.** Ở chi nhánh 18, strict p99 49.730–50.303 ms/recall 0.8493; relaxed 8.855–8.998 ms/recall 0.9013. Relaxed nới thứ tự khi quét; lab bọc CTE MATERIALIZED rồi `ORDER BY d+0` bên ngoài, LIMIT k ở trong (`vlab/txstore.py`, `_branch_sql`). Thiếu sort ngoài có thể sai thứ tự; sort lại không phục hồi hàng xóm bị bỏ lỡ hay bảo đảm exact top-k.

**C4.** [leak-20261207-102010.json](../results/leak-20261207-102010.json):

| Phép thử | Dòng thấy | Dòng chi nhánh khác |
|---|---:|---:|
| analyst + LOCAL branch | 1864 | 0 |
| analyst thiếu branch | 0 | 0 |
| pool giữ SET session cũ | 17605 | 17605 |
| view quyền owner | 180000 | 178136 |
| view security_invoker | 1864 | 0 |
| hàm DEFINER | 10 | 8 |
| hàm INVOKER | 2 | 0 |
| role BYPASSRLS | 180000 | 178136 |

Tám phép thử đúng kỳ vọng; các đường cố ý không an toàn vẫn rò. Biện pháp và kiểm thử CI đề xuất, dùng fixture có dữ liệu ở hai chi nhánh và kiểm cả kết quả hợp lệ để tránh test rỗng:

1. **Pool:** transaction + SET LOCAL theo claim đã xác thực, reset khi trả pool. Tái dùng một connection cho request A rồi B, sau đó request thiếu claim; assert B chỉ thấy dữ liệu B, thiếu claim bị từ chối/fail-closed. Báo lỗi khi context A tồn tại sang request sau.
2. **View:** `security_invoker=true`. Kiểm reloptions và gọi view bằng role ứng dụng ở chi nhánh A; assert sentinel của A hiện diện, sentinel B không xuất hiện. Báo lỗi nếu dùng quyền owner để lách policy.
3. **Hàm:** dùng SECURITY INVOKER cho đường ứng dụng. Kiểm `pg_proc.prosecdef=false`, gọi hàm với role/branch fixture; assert có kết quả A và không có B. Báo lỗi khi thuộc tính hoặc dữ liệu truy cập vượt quyền.
4. **Role:** app không superuser/BYPASSRLS, role ETL đặc quyền có allowlist/audit. CI kiểm thuộc tính và membership của đúng tài khoản kết nối; chạy probe dữ liệu chéo. Báo lỗi khi app có thể nhận quyền đặc biệt hoặc thấy sentinel B.

**C5.** Qdrant dùng filtered HNSW tại 17605 điểm khớp; payload-index scan exact tại 1864/358 điểm, theo `plan`. Ngưỡng ~2560 vector chỉ ứng với vector 10 chiều và ngưỡng dung lượng của phép đo, không là hằng số chung mọi chiều. Chọn gateway/data-access layer: token xác thực là nguồn branch_id, gateway tự gắn must-filter; chặn kết nối mạng trực tiếp tới Qdrant và không tin branch_id client gửi. CI thử bỏ/giả branch, gọi thẳng engine, kiểm dữ liệu trả về. Đổi lại cần vận hành gateway HA, quản lý credential, audit và kiểm mọi đường truy cập; Qdrant không cung cấp lớp policy SQL RLS thứ hai như Postgres.

## Phần D: cuộc đua giờ cao điểm

Cấu hình đã chọn: `team=hv2A202603503`, `engine=qd-turbo`, `opt=""` (mặc định, nén 4-bit), `set=ef=64`; 16 client/60 s, +50 hồ sơ/s, xoá 4 khách/s. [race-config.json](race-config.json) khớp lượt đạt trong [leaderboard.csv](../results/leaderboard.csv), dòng 3, và [race JSON](../results/race-hv2A202603503-qd-turbo-20261207-161754.json).

| Điều kiện | Kết quả lượt đạt | Ngưỡng |
|---|---:|---:|
| Recall@10 tập sống | 0.9533 | ≥ 0.90 |
| p99 toàn lượt | 17.02 ms | ≤ 25 ms |
| Insert lag p99 | 0.109 s | ≤ 2 s |
| Ghost | 0 | 0 |
| Lỗi | 0 | 0 |
| Write ratio | 0.996 | ≥ 0.95 |

**slo_met=True; điểm cục bộ 2229.7 QPS.** Erasure lag p99 **0.111 s**; write ratio chưa làm tròn `min(2995/3000,239/240)=0.995833`. Đã dùng 2/3 lượt. Lượt đầu giữ nguyên trong log: insert lag 3.817 s, score=0; không xoá lượt lỗi. Sau sửa xung đột đồng hồ Windows–WSL, churn mới có lag 0.111 s và lượt race đạt lag 0.109 s; đây là diễn biến quan sát, không thay số liệu cũ. Kết quả/thứ hạng chính thức vẫn do giảng viên replay.

Năm câu giải thích lựa chọn:

1. Qdrant nén đã có bằng chứng B1: qd-int8 đạt recall 0.9083 ở ef=32; điều này chỉ định hướng khảo sát nén, còn qd-turbo phải được xác nhận riêng bằng churn/race, không lấy số int8 gán cho Turbo.
2. A3 cho thấy tải 16 client đã gần bão hoà ở Postgres, vì vậy quyết định dùng kết quả mixed-load thực tế thay cho chỉ nhìn QPS sweep 8 client.
3. Churn Turbo sau sửa môi trường đạt recall 0.9522, p99 17.66 ms và insert lag 0.111 s (`churn-qd-turbo-20261207-161448.json`), hỗ trợ giữ ef=64 trước race; race xác nhận lại đủ sáu điều kiện.
4. C5 cho thấy Qdrant cần filter từ request, nên chấp nhận thêm gateway/kiểm soát mạng và CI của C4–C5 để bảo đảm cô lập; race không tự kiểm rò chi nhánh.
5. B2 thể hiện dao động giữa lượt chạy, nên ưu tiên mức có khoảng cách tới ngưỡng recall/p99 và đo cả ghi/xoá, giữ log đầy đủ thay vì chọn QPS cao nhất đơn độc; một lượt đạt chưa bảo đảm production.

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

**Đề xuất:** Postgres giữ dữ liệu chuẩn/lineage và quyết định quyền xoá; Qdrant là serving index có thể tái tạo, sau gateway bắt buộc branch filter. Căn cứ local: Turbo race **2229.7 QPS, recall 0.9533, p99 17.02 ms**, insert/erasure lag p99 **0.109/0.111 s**, 0 lỗi/ghost (JSON phần D). Chi nhánh 1% có fill=1 với Qdrant ở C, nhưng đó là bộ tổng hợp 10 chiều; catch@1% exact PaySim **0.8915** (`fraud.csv`, dòng 2) không phải catch đo trực tiếp của Turbo/Cohere. Trước production phải kiểm catch của toàn pipeline trên dữ liệu đại diện.

**Cô lập:** gateway lấy branch từ token, tự thêm filter; Qdrant chỉ nhận kết nối từ gateway. CI kiểm pool/view/DEFINER/role ở Postgres và filter bypass ở Qdrant như C4–C5. Rủi ro còn lại: lỗi gateway, credential đặc quyền, pipeline tái nạp và dữ liệu tồn trong backup.

**Dữ liệu/xoá:** không coi embedding tự động khử nhận dạng. Với vector còn liên kết customer_id, đề xuất bảo vệ theo mức dữ liệu nhạy cảm của lịch sử giao dịch: NĐ 356 Điều 4 khoản 1 điểm k, khoản 2; Luật 91 Điều 27 khoản 1. Luật 91 Điều 4 khoản 1 điểm d và Điều 14 quy định quyền/cơ chế xoá có điều kiện; NĐ 356 Điều 5 khoản 4 nêu phản hồi 02 ngày làm việc, xử lý 20 ngày trong trường hợp thông thường. Xoá theo lineage, ghi tombstone, chặn tái nạp và truyền tới index/cache/backup lifecycle; erasure lag 0.111 s chỉ đo bước kỹ thuật, không đo xác thực yêu cầu/quy trình. VACUUM/segment optimizer không chứng minh mọi byte/bản sao đã bị huỷ an toàn theo Điều 14 khoản 3. Không mặc định miễn xoá vì mục đích chống gian lận: nếu pháp chế xác nhận căn cứ lưu giữ theo Điều 14 khoản 2/Điều 19 hoặc luật chuyên ngành, cách ly hồ sơ và vector khỏi serving, giới hạn truy cập, thông báo lý do khi phù hợp Điều 14 khoản 5; báo cáo này không xác định ngoại lệ cụ thể.

**Vận hành:** giả định phục vụ khách 24/7, không chấp nhận dừng ngoài kế hoạch, dùng tiêu chí cấp 3 TT 09 Điều 5 khoản 4 điểm c để lập kế hoạch; cấp độ chính thức do đánh giá hệ thống, không suy từ 100K vector. Đề xuất chính sách nội bộ coi vector liên kết khách hàng là thông tin hạn chế tiếp cận, bảo vệ như thông tin bí mật (Điều 4, 8), mã hoá và quản lý khoá. Hai hệ thống cần backup/restore đã thử (Điều 22), log tập trung và đồng bộ giờ (Điều 26), tài khoản dịch vụ có chủ trách nhiệm/quyền tối thiểu (Điều 28, 30); bổ sung Qdrant làm tăng phạm vi audit và diễn tập khôi phục. TT 09 đã hết hiệu lực một phần; đây là thiết kế dựa các mục trong LEGAL_NOTES, không xác nhận toàn bộ nghĩa vụ hiện hành.

**Rollback:** giữ phiên bản index/feature trước, dual-write có đối soát, canary và theo dõi catch; nếu giảm chất lượng, chuyển alias/route về phiên bản cũ khi vẫn đáp ứng phân quyền/tombstone. Mục tiêu chuyển route vài phút là giả định thiết kế, chưa được đo; không rollback bằng tái nạp bản đã xoá. Giới hạn: PaySim mô phỏng, Cohere proxy, 100K nằm trong RAM, closed loop có coordinated omission, A/B trước sửa đồng hồ; cần open-loop/mixed-load, dữ liệu thật được phép và kiểm tra tuân thủ trước triển khai.

Nguồn pháp lý: [LEGAL_NOTES của lab](../docs/LEGAL_NOTES.md); [Luật 91/2025/QH15, bản ký](https://datafiles.chinhphu.vn/cpp/files/vbpq/2025/7/91qh.signed.pdf); [NĐ 356/2025/NĐ-CP, bản ký](https://datafiles.chinhphu.vn/cpp/files/vbpq/2026/01/356-nd.signed.pdf); [TT 09/2020 bản gốc](https://congbao.chinhphu.vn/tai-ve-van-ban-so-09-2020-tt-nhnn-32321-33063?format=pdf); [thuộc tính hiệu lực TT 09](https://vbpl.moj.gov.vn/laichau/Pages/vbpq-thuoctinh.aspx?ItemID=144532). NĐ 13/2023 hết hiệu lực, không dùng làm căn cứ đang áp dụng. Phần này là phân tích kỹ thuật của bài mô phỏng, không phải tư vấn pháp lý; cần rà soát văn bản hiện hành khi áp dụng thực tế.

## Ghi chú dùng AI

ChatGPT/Codex hỗ trợ đọc tài liệu, thiết lập Python/WSL/Docker, chạy lệnh đo trên máy học viên, chẩn đoán đồng hồ, đối chiếu CSV/JSON. 
