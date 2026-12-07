# Báo cáo Lab 21: tra giao dịch tương tự trong luồng phê duyệt thẻ

Họ tên: Chu Quang Linh · MSSV: 2A202603809 · Mã học viên (`--team`): 2A202603809

Máy đo: CPU AMD Ryzen 7 5800H with Radeon Graphics; 8 lõi vật lý / 16 luồng; RAM hệ điều hành nhận khoảng 15,40 GiB; Windows 11 Home Single Language (10.0.26300); compose dùng `compose.yaml`. Mỗi engine được ghim 4 lõi và giới hạn 3 GB RAM theo compose. Thông tin máy được đọc bằng CIM.

Quy ước: số đo được dẫn tới CSV/JSON; ngân sách, hệ số dự phòng và mục tiêu rollback là các giả định thiết kế được lựa chọn trong bài, không phải phép đo. Dòng CSV tính cả dòng tiêu đề; dấu chấm trong bảng là dấu thập phân. Báo cáo gồm Phần A–E, với memo Phần E tối đa 1 trang.

## Phần A: ngân sách SLO

**A1.** Bảng chia ngân sách 100 ms:

| Bước trong luồng phê duyệt | Ước lượng (ms) | Lý do |
|---|---:|---|
| Mạng và API vào/ra | 15 | Dự trù truyền nhận và xử lý giao thức |
| Xác thực, rule engine | 10 | Kiểm quyền và các luật đơn giản trước mô hình |
| Tra vector | 25 | Giới hạn thành phần theo đề bài |
| Feature còn lại và model | 25 | Dự trù tính feature, suy luận và tổng hợp điểm |
| Ghi quyết định và audit | 10 | Dự trù ghi nhận quyết định |
| Dự phòng dao động | 15 | Khoảng đệm cho hàng đợi và jitter |

Tổng ngân sách đề xuất là 100 ms; các số chia bước ở trên là giả định, chưa đo cả luồng. Trung bình có thể thấp dù một phần giao dịch bị chậm; p99 theo dõi đuôi độ trễ ảnh hưởng quyết định phê duyệt. Mốc 25 ms là ngân sách cho vector. Không cộng các p99 thành phần rồi coi đó là p99 toàn luồng: vẫn phải đo end-to-end và xét tương quan giữa các bước.

**A2.** p50 và p99 của exact search trên PaySim (`results/fraud.csv`, dòng 2, `index=none`, `setting=exact`): **10,366 ms / 11,413 ms**. Ở bộ PaySim khoảng 70.119 dòng, 10 chiều và 1 client, exact đang nằm trong ngân sách 25 ms; chưa có bằng chứng buộc phải dùng ANN ở điều kiện đó. Nếu giả định thời gian quét tăng tuyến tính theo N, ngưỡng cảnh báo là 70.119 × 25 / 11,413 ≈ 154 nghìn dòng. Đây là ngoại suy, không phải ngưỡng bắt buộc đã đo: concurrency, cache, chiều vector và băng thông bộ nhớ có thể làm ngưỡng thay đổi.

**A3.** Vùng đầu gối nằm khoảng **8–16 client**: tăng 8→16 chỉ tăng QPS từ 2389,9 lên 2486,1 trong khi p99 tăng 6,93→11,66 ms; lên 32 client, QPS giảm còn 2449,4 và p99 26,64 ms vượt SLO (`ramp.csv`, dòng 5–7). Little dùng độ trễ trung bình tính bằng giây: 2389,9 × 0,00335 ≈ 8,01 và 2486,1 × 0,00644 ≈ 16,01, gần số client. Lấy điểm 8 client để lập kế hoạch, công suất thuần cho 2.000 TPS cần ceil(2000/2389,9)=**1 replica**. Nếu đặt giả định chỉ khai thác 80% công suất đo được, cần ceil(2000/(0,8×2389,9))=**2 replica**; đề xuất 2 để chia tải và có dự phòng. Khi mất một replica, 2.000 TPS vẫn thấp hơn công suất thuần đã đo nhưng không còn khoảng đệm 20%. Các tính toán này chưa chứng minh HA, cân bằng tải hoặc replication lag; ramp chỉ đo đọc trên Cohere.

Số đo nguồn cho A3: `results/ramp.csv`; `pg-hnsw, ef_search=40`.

| conc | QPS | mean (ms) | p99 (ms) | L=X*R | dòng CSV |
| --- | --- | --- | --- | --- | --- |
| 1 | 512.6 | 1.95 | 3.55 | 1.0 | 2 |
| 2 | 1025.1 | 1.95 | 3.59 | 2.0 | 3 |
| 4 | 1909.0 | 2.09 | 4.36 | 3.99 | 4 |
| 8 | 2389.9 | 3.35 | 6.93 | 8.01 | 5 |
| 16 | 2486.1 | 6.44 | 11.66 | 16.01 | 6 |
| 32 | 2449.4 | 13.07 | 26.64 | 32.01 | 7 |
| 64 | 2372.9 | 27.01 | 75.54 | 64.09 | 8 |

![Ramp](../results/ramp.png)

## Phần B: index và đánh đổi

**B1.** Bảng cấu hình (ít nhất 3, tính cả `pg-hnsw`, có ít nhất 1 Postgres không phải HNSW float32 và 1 Qdrant có nén). Kèm `results/pareto.png`.

| engine | --opt | build (s) | dung lượng (MB) | RAM (MB) | --set nhỏ nhất đã đo đạt recall ≥ 0,90 | recall | QPS | dòng sweep.csv |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `pg-hnsw` | `""` | 64.1 | 371.1 | 890.0 | `ef_search=20` | 0.9088 | 3315.5 | 3 |
| `pg-vchordrq` | `""` | 11.1 | 394.4 | 920.6 | `probes=10` | 0.9033 | 2249.0 | 14 |
| `qd-int8` | `""` | 8.0 | 755.0 | 916.6 | `ef=32` | 0.9023 | 3135.2 | 19 |

Nguồn: `results/sweep.csv`. Điểm trong bảng là giá trị núm search nhỏ nhất trong dải đã đo đạt recall ≥ 0,90, không phải khẳng định tối ưu ngoài dải đo. Dung lượng Postgres là index; Qdrant là disk do adapter báo. RAM là bộ nhớ container do Docker báo tại build, gồm page cache.

![Recall–QPS](../results/pareto.png)

VectorChord build nhanh hơn HNSW **64,1/11,1 ≈ 5,77 lần** ở lượt đo B1. Tại các điểm đầu tiên đạt recall ≥ 0,90, QPS lần lượt 2249,0 và 3315,5; dung lượng index 394,4 và 371,1 MB (`sweep.csv`, dòng 3, 14). Như vậy build nhanh chưa đồng nghĩa search nhanh hoặc index nhỏ hơn trong phép đo này. IVF giảm số cụm quét nhưng phải tăng probes để tăng recall, đổi thêm CPU và latency; RaBitQ ước lượng khoảng cách rồi chấm lại ứng viên. Không kết luận cho mọi bộ dữ liệu từ hai điểm có recall khác nhau. `halfvec`: chưa chạy `pg-halfvec`, chưa có số đo để kết luận mức giảm dung lượng hoặc thay đổi QPS.

**B2.** Ba lần chạy lại cùng một điểm (cấu hình: `pg-hnsw`, `opt=""`, `ef_search=40`, 8 client): QPS **2346.2; 2474.9; 2436.9**; recall đều **0,9548** (`results/sweep.csv`, dòng 8, 9, 10). Trung bình QPS là **2419,33**, độ lệch chuẩn mẫu **66,12** (CV **2,73%**); khoảng max−min là **128,7 QPS**, tương đương **5,32%** trung bình (tính từ ba dòng trên). Chênh lệch cỡ vài phần trăm chưa đủ thuyết phục. Có thể dùng mức lớn hơn khoảng dao động 5,32% như mốc sàng lọc ban đầu, nhưng không coi đó là kiểm định thống kê: cần lặp A/B cùng điều kiện và xem chênh lệch có nhất quán không. Recall không đổi trong ba lượt query trên cùng index; điều này không chứng minh recall không dao động khi build lại.

**B3.** Bảng PaySim (`results/fraud.csv`):

| index | tham số | recall@k | fill | catch@1% | AUC | p99 (ms) | dòng fraud.csv |
| --- | --- | --- | --- | --- | --- | --- | --- |
| `none` | `exact` | 1 | 1 | 0.8915 | 0.9796 | 11.413 | 2 |
| `hnsw` | `m=16,ef_construction=64; hnsw.ef_search=5` | 0.4752–0.4887 | 0.5006–0.5007 | 0.8643–0.8968 | 0.9636–0.9685 | 0.988–1.074 | 3, 12, 21 |
| `hnsw` | `m=16,ef_construction=64; hnsw.ef_search=10` | 0.9362–0.9729 | 1 | 0.869–0.8906 | 0.976–0.9792 | 1.11–1.18 | 4, 13, 22 |
| `hnsw` | `m=16,ef_construction=64; hnsw.ef_search=20` | 0.9434–0.9766 | 1 | 0.8719–0.8911 | 0.9767–0.9794 | 1.158–1.167 | 5, 14, 23 |
| `hnsw` | `m=16,ef_construction=64; hnsw.ef_search=40` | 0.9524–0.9807 | 1 | 0.8752–0.8913 | 0.9775–0.9795 | 1.207–1.264 | 6, 15, 24 |
| `hnsw` | `m=16,ef_construction=64; hnsw.ef_search=100` | 0.9597–0.984 | 1 | 0.8816–0.8915 | 0.9787–0.9795 | 1.386–1.587 | 7, 16, 25 |
| `hnsw` | `m=4,ef_construction=16; hnsw.ef_search=5` | 0.4048–0.4594 | 0.5005–0.5006 | 0.8279–0.8727 | 0.937–0.9623 | 0.921–1.004 | 8, 17, 26 |
| `hnsw` | `m=4,ef_construction=16; hnsw.ef_search=10` | 0.7422–0.8816 | 1 | 0.8403–0.8798 | 0.9491–0.9773 | 1.017–1.128 | 9, 18, 27 |
| `hnsw` | `m=4,ef_construction=16; hnsw.ef_search=20` | 0.7547–0.8969 | 1 | 0.8511–0.8842 | 0.9534–0.9781 | 1.071–1.104 | 10, 19, 28 |
| `hnsw` | `m=4,ef_construction=16; hnsw.ef_search=40` | 0.7641–0.9099 | 1 | 0.8588–0.8904 | 0.9577–0.9789 | 1.084–1.151 | 11, 20, 29 |
| `ivfflat` | `lists=265; ivfflat.probes=1` | 0.8765 | 0.9997 | 0.8933 | 0.9765 | 1.034 | 30 |
| `ivfflat` | `lists=265; ivfflat.probes=2` | 0.9779 | 1 | 0.8913 | 0.979 | 1.246 | 31 |
| `ivfflat` | `lists=265; ivfflat.probes=4` | 0.9986 | 1 | 0.8913 | 0.9796 | 1.761 | 32 |
| `ivfflat` | `lists=265; ivfflat.probes=8` | 0.9999 | 1 | 0.8915 | 0.9796 | 2.405 | 33 |
| `ivfflat` | `lists=265; ivfflat.probes=32` | 1 | 1 | 0.8915 | 0.9796 | 6.311 | 34 |

Các cấu hình HNSW có 3 lần build; mỗi khoảng trong bảng là min–max của riêng cột đó qua 3 lần, không phải các chỉ số ghép thành một lượt chạy. Các cấu hình exact và IVFFlat có một lần đo. Dữ liệu từng lượt nằm ở các dòng CSV được ghi trong bảng.

- **B3a.** HNSW `ef_search=5`, k=10 cho fill khoảng 0,5005–0,5007 ở cả hai cấu hình (`fraud.csv`, dòng 3, 8, 12, 17, 21, 26): ngân sách tìm kiếm chỉ đủ khoảng 5 kết quả cho yêu cầu 10. Truy vấn vẫn hoàn tất, không phát sinh exception vì thiếu hàng. Cần giám sát returned_count, fill và tỷ lệ truy vấn trả ít hơn k, theo từng bộ lọc/chi nhánh; đối chiếu recall bằng exact trên mẫu và catch ở FPR cố định khi có nhãn.
- **B3b.** So với exact (recall 1; catch 0,8915), `m=16, ef=5` có recall 0,4752–0,4887 nhưng catch 0,8643–0,8968; recall mất hơn 51 điểm phần trăm trong khi catch có thể giảm 2,72 điểm hoặc tăng 0,53 điểm. Với `m=4, ef=10` (fill=1), recall là 0,7422–0,8816 và catch 0,8403–0,8798 (`fraud.csv`, dòng 2–4, 9, 12–13, 18, 21–22, 27). Hai cách giảm chất lượng tìm kiếm không gây cùng mức giảm catch. Recall đếm hàng xóm theo khoảng cách, còn điểm gian lận dùng nhãn và trọng số 1/(d+0,001); giữ/mất một hàng xóm rất gần có thể quan trọng hơn nhiều hàng xa. Feature trùng và cụm gian lận PaySim cũng làm một tập hàng xóm khác vẫn giữ nhãn tương tự. Chênh lệch giữa các build khá lớn, nhất là m=4, nên không lấy một build làm quy luật. Cần cả recall làm rào chất lượng ANN và catch@FPR làm thước đo nghiệp vụ; không dùng recall thay catch.
- **B3c.** Exact có p99 11,413 ms; HNSW m=16, ef=40 có p99 1,207–1,264 ms nhưng recall 0,9524–0,9807 và catch 0,8752–0,8913 (`fraud.csv`, dòng 2, 6, 15, 24). ANN mua thêm dư địa latency/CPU và khả năng tăng quy mô, đổi rủi ro mất hàng xóm; ở quy mô hiện tại exact vẫn là lựa chọn cần cân nhắc. Ngoại suy thô 100 triệu dòng: 11,413 × 100.000.000/70.119 ≈ 16,3 giây cho một truy vấn exact; riêng 10 feature float32 đã khoảng 4 GB, chưa tính metadata. Đây không phải dự báo p99 đã đo vì cache và băng thông thay đổi. Không chuyển kết quả PaySim 10 chiều thành kết quả Cohere 768 chiều.
- **B3d.** Khi phân phối hoặc kiểu gian lận thay đổi, bộ nhớ cũ có thể thiếu các mẫu phù hợp, khiến catch giảm dù recall so với exact trên chính bộ nhớ đó vẫn cao. Lab nêu PaySim có tỷ lệ gian lận thay đổi theo tuần; chưa đo một đường catch theo thời gian nên không khẳng định mức suy giảm cụ thể. Cần backtest theo cửa sổ thời gian, nhãn trễ và giám sát catch@FPR; cập nhật mẫu vừa xác nhận trong 2 s giúp giảm độ cũ nhưng không tự xử lý mọi concept drift hoặc độ trôi tâm cụm IVF.

## Phần C: lọc theo chi nhánh và RLS

Bảng Phần C (`results/branch.csv`):

| chi nhánh (tỉ lệ) | chế độ | fill | recall | p99 (ms) | foreign_rows | plan | dòng branch.csv |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 (9.78%) | `post-filter` | 0.391 | 0.3797 | 1.603–1.757 | 0 | P1 | 2, 23 |
| 1 (9.78%) | `iterative-strict` | 1 | 0.952 | 1.832–2.006 | 0 | P1 | 3, 24 |
| 1 (9.78%) | `iterative-relaxed` | 1 | 0.954 | 1.724–2.216 | 0 | P1 | 4, 25 |
| 1 (9.78%) | `exact-btree` | 1 | 1 | 10.855–17.014 | 0 | P2 | 5, 26 |
| 1 (9.78%) | `rls` | 0.391 | 0.3797 | 4.052–10.994 | 0 | P1 | 6, 27 |
| 1 (9.78%) | `rls-iterative` | 1 | 0.952 | 7.557–13.464 | 0 | P1 | 7, 28 |
| 1 (9.78%) | `qdrant` | 1 | 0.9967 | 4.574–15.863 | 0 | P3 | 8, 29 |
| 18 (1.04%) | `post-filter` | 0.046 | 0.0453 | 1.408–1.686 | 0 | P1 | 9, 30 |
| 18 (1.04%) | `iterative-strict` | 1 | 0.9323 | 8.806–22.004 | 0 | P1 | 10, 31 |
| 18 (1.04%) | `iterative-relaxed` | 1 | 0.957 | 6.426–9.86 | 0 | P1 | 11, 32 |
| 18 (1.04%) | `exact-btree` | 1 | 1 | 2.943–3.943 | 0 | P2 | 12, 33 |
| 18 (1.04%) | `rls` | 0.046 | 0.0453 | 3.957–5.368 | 0 | P1 | 13, 34 |
| 18 (1.04%) | `rls-iterative` | 1 | 0.9323 | 11.675–17.873 | 0 | P1 | 14, 35 |
| 18 (1.04%) | `qdrant` | 1 | 1 | 2.677–5.409 | 0 | P4 | 15, 36 |
| 95 (0.20%) | `post-filter` | 1 | 1 | 1.285–2.695 | 0 | P2 | 16, 37 |
| 95 (0.20%) | `iterative-strict` | 1 | 1 | 1.382–1.996 | 0 | P2 | 17, 38 |
| 95 (0.20%) | `iterative-relaxed` | 1 | 1 | 1.351–2.287 | 0 | P2 | 18, 39 |
| 95 (0.20%) | `exact-btree` | 1 | 1 | 2.334–2.993 | 0 | P2 | 19, 40 |
| 95 (0.20%) | `rls` | 1 | 1 | 4.131–19.576 | 0 | P2 | 20, 41 |
| 95 (0.20%) | `rls-iterative` | 1 | 1 | 6.687–7.691 | 0 | P2 | 21, 42 |
| 95 (0.20%) | `qdrant` | 1 | 1 | 2.394–3.653 | 0 | P5 | 22, 43 |

Mỗi tổ hợp có 2 lần đo; các khoảng là min–max theo từng cột. Tỉ lệ chi nhánh lấy từ cột `share` (đã làm tròn trong CSV). Mã plan chép từ cột `plan`:

- `P1`: `HNSW index scan`.
- `P2`: `btree bitmap + sort`.
- `P3`: `qdrant filtered HNSW: 17605 points match, full_scan_threshold ~2560 vectors`.
- `P4`: `qdrant payload-index scan (exact): 1864 points match, full_scan_threshold ~2560 vectors`.
- `P5`: `qdrant payload-index scan (exact): 358 points match, full_scan_threshold ~2560 vectors`.

- **C1.** Với giả định ứng viên trộn đều, số hàng hợp lệ ≈ ef×p và fill ≈ min(1,ef×p/k). Dùng ef=40, k=10 và share trong CSV: chi nhánh 9,78% kỳ vọng 3,912 hàng (fill 0,3912), đo 0,391; chi nhánh 1,04% kỳ vọng 0,416 hàng (fill 0,0416), đo 0,046 cho cả post-filter và RLS (`branch.csv`, dòng 2, 6, 9, 13). Đây là heuristic, không bảo đảm độc lập vì branch và feature có thể tương quan. Ở chi nhánh khoảng 0,20%, heuristic cho fill khoảng 0,008 nhưng đo fill=1 vì planner dùng btree và exact, không phải HNSW post-filter (dòng 16–21). Người dùng chi nhánh 1% thường chỉ thấy rất ít hàng, thậm chí rỗng. Kết quả rỗng vẫn có foreign_rows=0, nên phải kiểm đồng thời cô lập, fill và recall.
- **C2.** Chi nhánh nhỏ nhất dùng btree bitmap + sort, quét tập nhỏ rồi tính khoảng cách nên recall=1 (`branch.csv`, dòng 16–21, 37–42). Với chi nhánh 9,78%, exact-btree có p99 10,855–17,014 ms, còn iterative-strict 1,832–2,006 ms với recall 0,952 (dòng 3, 5, 24, 26). Ở chi nhánh 1,04%, exact-btree có p99 2,943–3,943 ms và recall=1 (dòng 12, 33). Luật đề xuất: với số hàng khớp nhỏ, ưu tiên exact sau btree; với tập lớn, cân nhắc ANN iterative. Xác định ngưỡng bằng cardinality và đo cả hai đường dưới role ứng dụng, không cố định một tỷ lệ cho mọi chiều vector và tải.
- **C3.** Ở chi nhánh 1,04%, strict có fill=1, recall 0,9323, p99 8,806–22,004 ms; relaxed có fill=1, recall 0,957, p99 6,426–9,860 ms (`branch.csv`, dòng 10–11, 31–32). Kết quả gợi ý relaxed có lợi trong ca này nhưng hai lượt và khoảng p99 còn chồng lấn không chứng minh lợi thế phổ quát. Strict giữ thứ tự khoảng cách khi quét; relaxed cho phép lệch thứ tự để mở rộng tìm kiếm linh hoạt hơn. Phải vật hoá tập ứng viên rồi ORDER BY d+0 ở ngoài; nếu quên, vị trí top-k có thể không theo khoảng cách, làm sai logic dùng thứ hạng/trọng số. Sắp xếp lại chỉ sửa thứ tự tập đã tìm, không biến ANN thành exact.
- **C4.** Kết quả `leak` (`results/leak-*.json`):

| phép thử | số dòng thấy | dòng chi nhánh khác | ý nghĩa |
| --- | --- | --- | --- |
| analyst + SET LOCAL branch | 1864 | 0 | Role thường và ngữ cảnh transaction giới hạn đúng chi nhánh |
| analyst, quên đặt branch | 0 | 0 | Fail-closed; không có ngữ cảnh thì không thấy dữ liệu |
| pool: request trước SET (session), request sau quên | 17605 | 17605 | Ngữ cảnh session còn bám vào connection, gây rò chi nhánh trước |
| view của superuser (security_invoker=false) | 180000 | 178136 | Quyền owner superuser làm view bỏ qua RLS |
| view security_invoker=true | 1864 | 0 | View dùng quyền người gọi, áp RLS trong phép thử |
| hàm SECURITY DEFINER (top-k) | 10 | 8 | Hàm dùng quyền owner, top-k gồm hàng chi nhánh khác |
| hàm SECURITY INVOKER (top-k) | 2 | 0 | Không rò trong phép thử nhưng chỉ trả 2/10 hàng; cô lập chưa đủ |
| role BYPASSRLS (etl_job) | 180000 | 178136 | Quyền ETL vượt RLS; không được dùng cho truy vấn ứng dụng |

Nguồn: `results/leak-20261208-025700.json`, 8 phần tử theo đúng thứ tự trong JSON. Các giá trị `pass=true` trong tệp là kết quả so với kỳ vọng của từng phép thử, không đồng nghĩa mọi đường truy cập đều không rò dữ liệu.

Bốn kiểm thử CI dưới đây là đề xuất, chưa được triển khai/chạy như một bộ CI trong lab:

1. **Pool:** dùng SET LOCAL trong transaction, đặt branch cho từng request từ danh tính tin cậy và reset connection khi trả pool. CI tái sử dụng đúng một connection: request A kết thúc; request B quên branch phải trả 0, B đặt đúng branch phải không thấy A.
2. **View:** dùng security_invoker=true và role ứng dụng NOBYPASSRLS; FORCE RLS cho owner thường. CI truy vấn bảng và view bằng role ứng dụng ở từng branch, khẳng định foreign_rows=0 và kiểm thuộc tính view. Superuser vẫn vượt FORCE RLS.
3. **Hàm:** ưu tiên SECURITY INVOKER; không cấp EXECUTE công khai cho hàm đặc quyền. CI gọi top-k qua hàm bằng role ứng dụng, kiểm mọi branch_id thuộc quyền người gọi, cùng fill/recall; role không được cấp quyền phải bị từ chối.
4. **BYPASSRLS:** tách credential ETL khỏi API, giới hạn và audit role đặc quyền. CI kiểm role ứng dụng không superuser, không BYPASSRLS và không thể SET ROLE sang ETL; đường truy vấn ứng dụng vẫn phải foreign_rows=0. Các phép thử này không chứng minh cơ chế xác thực danh tính bên ngoài DB; GUC branch không tự là bằng chứng phân quyền.
- **C5.** Cột plan do adapter suy ra từ cardinality và full_scan_threshold=100 KiB, tương đương 100×1024/(10×4)=2560 vector, không phải trace EXPLAIN của server. Chi nhánh có 17.605 hàng dùng filtered HNSW (recall 0,9967); 1.864 và 358 hàng dùng payload-index scan exact (recall=1), tương tự luật chọn exact cho tập nhỏ ở C2 (`branch.csv`, dòng 8, 15, 22, 29, 36, 43; `vlab/txstore.py`). Thiết kế đề xuất chặn truy cập Qdrant trực tiếp, chỉ cho API tin cậy gọi; API lấy branch từ danh tính/claim đã xác thực, tự gắn filter và từ chối yêu cầu thiếu ngữ cảnh hoặc đòi branch khác. Tạo payload index trước khi nạp. Cái giá là thêm một lớp phải bảo vệ, vận hành và đo latency; cần test cố tình bỏ/sửa filter. Cơ chế API này chưa được triển khai trong lab.

## Phần D: cuộc đua giờ cao điểm

Dòng leaderboard tốt nhất: `results/leaderboard.csv`, dòng 3 (2026-12-08 03:21:56); JSON tương ứng: `results/race-2A202603809-pg-hnsw-20261208-032156.json`. Team `2A202603809`, engine `pg-hnsw`, `opt=""`, `set="ef_search=40"`; **QPS 2287,0; p99 13,32 ms; recall 0,9551; 0 lỗi; 0 ghost; slo_met=True; score=2287,0**. Đã dùng 2/3 lượt race. Lượt trước (CSV dòng 2) có `slo_met=False`, `failed=fresh`, insert lag p99 3,826 s; giữ nguyên kết quả lượt đó.

`insert_lag_p99_s`: **0,798 s** · `erasure_lag_p99_s`: **0,795 s** · `write_ratio`: **0,996** (giá trị làm tròn trong leaderboard). JSON ghi **2990/3000 insert**, **239/240 khách được xoá**, **656 dòng xoá**; write ratio chưa làm tròn = min(2990/3000, 239/240) = 0,995833… Nguồn: các trường `writes`, `checks`, `load`, `ghost_hits` trong JSON trên.

Năm câu giải thích lựa chọn HNSW:

1. Tại ef_search=40, ramp 16 client có p99 11,66 ms, còn 32 client là 26,64 ms, nên cấu hình có bằng chứng phù hợp cửa sổ 16 client nhưng không thể tăng concurrency vô hạn (`ramp.csv`, dòng 6–7).
2. Chọn ef_search=40 thay vì điểm đầu tiên ef_search=20 giúp recall sweep tăng từ 0,9088 lên 0,9548, đổi QPS từ 3315,5 xuống 2521,6 để có khoảng cách chất lượng với ngưỡng 0,90 (`sweep.csv`, dòng 3–4).
3. B2 có dao động QPS 5,32%, nên không ưu tiên chênh lệch QPS rất nhỏ hơn tính ổn định SLO; race đầu tuy QPS cao hơn vẫn có điểm 0 do insert lag (`sweep.csv`, dòng 8–10; `leaderboard.csv`, dòng 2–3).
4. B3 cho HNSW m=16, ef=40 có catch 0,8752–0,8913, trong khi exact là 0,8915, nên recall đạt không đủ bảo đảm chất lượng nghiệp vụ và cần kiểm catch ở FPR cố định (`fraud.csv`, dòng 2, 6, 15, 24).
5. C cho thấy RLS đơn thuần tại chi nhánh 1,04% chỉ có fill 0,046, nên lựa chọn engine phải đi kèm đường lọc đúng và kiểm leak; race không đo filter chi nhánh, do đó chưa chứng minh toàn bộ luồng ngân hàng đạt SLO (`branch.csv`, dòng 13, 34; `leak-20261208-025700.json`).

## Phần E: memo kiến trúc cho hội đồng rủi ro (tối đa 1 trang)

**Đề xuất có điều kiện: Postgres giữ nguồn, Qdrant giữ bản sao vector phục vụ tìm kiếm.** Đây là kiến trúc mục tiêu học viên đã chọn để tách tài nguyên search; chỉ triển khai khi kiểm chứng đồng bộ, phân quyền và xoá đầu cuối. Race nộp vẫn là Postgres/HNSW.

1. **Bằng chứng.** Qdrant int8, ef=64, churn 16 client đạt 2135,7 QPS, p99 20,60 ms, recall 0,9519, insert/erasure lag p99 0,127/0,147 s và 0 lỗi/ghost (`churn-qd-int8-20261208-030016.json`, load/writes). Chi nhánh khoảng 1% có fill=1 và recall=1 (`branch.csv`, dòng 15, 36), nhưng là phép đo riêng trên bộ sinh 10 chiều. Chưa có catch PaySim cho Qdrant: baseline exact là 0,8915; HNSW ef=40 là 0,8752–0,8913 (`fraud.csv`, dòng 2, 6, 15, 24), không gán chúng cho Qdrant.
2. **Cô lập.** API gắn filter branch từ danh tính xác thực; không cho người dùng truy cập Qdrant trực tiếp. C4 đã minh hoạ rò qua pool, view, DEFINER và BYPASSRLS; cần kiểm thử các đường này cùng request cố tình thiếu/sửa filter. API, credential đặc quyền và đường đồng bộ vẫn là rủi ro chưa đo.
3. **Dữ liệu và xoá.** Theo [Luật 91](https://chinhphu.vn/?pageid=27160&docid=214590), Điều 4.1.d và 14, quyền xoá có điều kiện; [NĐ 356](https://chinhphu.vn/?pageid=27160&docid=216387), Điều 4.1.k, 4.2 đặt yêu cầu với dữ liệu giao dịch nhạy cảm. Khi còn customer_id/lineage, chưa có căn cứ coi vector là khử nhận dạng; đề xuất hạn chế truy cập, bảo vệ như dữ liệu nguồn, chờ tổ chức xác nhận phân loại. Xoá theo lineage ở cả hai hệ thống, theo dõi hoàn tất và xử lý backup/WAL; VACUUM/optimizer và 0 ghost không chứng minh xoá an toàn khỏi mọi bản sao (Luật 91, Điều 14.3). Lag cục bộ 0,147 s ngắn hơn thời hạn xử lý tại NĐ 356 Điều 5.4 (phản hồi 2 ngày làm việc; thực hiện 20 ngày, 30 ngày nếu cần bên xử lý/thứ ba), nhưng chưa đo quy trình phê duyệt, đồng bộ và backup. Không tự áp ngoại lệ giữ hồ sơ: phải xác nhận căn cứ Điều 14.2/19 và luật chuyên ngành; nếu được giữ, đề xuất vùng lưu hạn chế tách khỏi chỉ mục tra cứu thường.
4. **Vận hành.** Với giả định dịch vụ khách hàng 24/7, lấy yêu cầu từ cấp 3 làm cơ sở thiết kế theo TT 09 Điều 5.4.c; nếu phục vụ từ 10 triệu khách phải xét Điều 5.5.b, chưa thể suy cấp độ từ 100K vector lab. Phân loại thông tin và mã hoá theo Điều 4, 8 cần tổ chức phê duyệt. Khi áp yêu cầu cấp 3: backup tự động trong 24 giờ, chuyển bản sao nơi khác ngày làm việc kế tiếp, thử khôi phục hằng năm (Điều 22); log tập trung, 3 tháng online/1 năm sao lưu (Điều 26); tài khoản dịch vụ có người chịu trách nhiệm, đặc quyền tối thiểu và kiểm soát quản trị (Điều 28, 30). Qdrant và đường đồng bộ thêm nghĩa vụ giám sát, audit, backup và thử khôi phục. TT 09 hiện được [CSDL quốc gia](https://vbpl.moj.gov.vn/laichau/Pages/vbpq-thuoctinh.aspx?ItemID=144532) ghi hết hiệu lực một phần; cần đối chiếu các điều áp dụng với văn bản sửa đổi trước triển khai, không coi đây là kết luận pháp lý đầy đủ.
5. **Rollback.** Thiết kế đề xuất giữ phiên bản index/collection cũ cập nhật, giám sát catch@FPR rồi chuyển router về bản đã kiểm chứng nếu chất lượng giảm. Mục tiêu chuyển trong 60 s là giả định cần diễn tập, chưa phải RTO đo được; không đợi build lại khi xử lý sự cố. Lab build thay index cùng họ nên chưa kiểm chứng cơ chế song song này (đối chiếu yêu cầu khôi phục khi thay đổi tại TT 09 Điều 41).
6. **Giới hạn.** PaySim mô phỏng; Cohere chỉ là proxy, không chứng minh hiệu quả chống gian lận thật. Closed loop có coordinated omission; 100K vector vừa RAM khác quy mô lớn. Chưa đo tải open loop, failover, replication hay đồng bộ Postgres→Qdrant; số đo riêng từng engine không chứng minh kiến trúc kết hợp đạt 25 ms/2 s.

## Ghi chú dùng AI

Học viên quyết định cấu hình race HNSW và hướng kiến trúc kết hợp, đã đọc và xác nhận toàn bộ nội dung báo cáo phù hợp với ý của mình. OpenAI Codex hỗ trợ đọc tài liệu, chuẩn bị/chạy công cụ lab, đối chiếu CSV/JSON, tính toán và biên tập nội dung theo yêu cầu. Các nguồn số đo và phép tính được ghi trong từng phần; đã thực hiện kiểm tra tự động bằng checksum, `labkit` và kiểm định dạng.
