# Dashboard Hành Động v2 · Nhóm Dai

> **Tình huống (thật, nhóm tự quan sát được):** nhóm Dai dùng trợ lý AI Claude để làm các bài lab K5 hằng ngày. Bằng chứng lấy từ chính các repo lab đã nộp của nhóm (`AI_SUPPORT_LOG`, lịch sử commit), không dùng dữ liệu của người ngoài nhóm.
> Mỗi người chỉ sửa mục có tên mình để tránh xung đột. Xóa các dòng hướng dẫn `>` và `[...]` trước khi nộp.
> Số chưa đo ghi `Chưa đo` + người đo + cách lấy mẫu + ngày dự kiến. Không điền số giả.

---

## 1. Phạm vi · *Owner: Huy* · P1, P2

| Mục | Nội dung |
|---|---|
| Công cụ AI và chức năng liên quan | **Claude** (Claude Code chạy trên máy, đọc được repo lab; và Claude trên trình duyệt). Chức năng trong phạm vi: **đọc đề/dữ liệu nguồn và soạn nháp sản phẩm lab** (bảng Markdown, số liệu tính từ dữ liệu, nhận định, prototype). Ngoài phạm vi: Antigravity/Gemini và các công cụ AI khác nhóm từng dùng; một nguyên nhân chỉ phân tích trên một công cụ. |
| Nhóm người dùng chính | **3 học viên nhóm Dai (K5 · Track 1)** khi làm bài lab, cả bài cá nhân lẫn bài nhóm. Mỗi người vừa là người giao việc cho AI vừa là người kiểm đầu ra phần mình phụ trách. |
| Người quyết định / chịu trách nhiệm dữ liệu / nhận ca chuyển cấp | **Người quyết định:** nhóm trưởng của từng lab (Day26: Huy), chốt nội dung bản nộp. **Chịu trách nhiệm dữ liệu:** người phụ trách từng phần (ghi trong `TEAM.md`); dữ liệu nguồn là đề, dataset và repo của lớp. **Nhận ca chuyển cấp:** nhóm trưởng nhận các điểm chưa chắc (số không truy được nguồn, nhận định AI tự thêm); người chấm của lớp là người nhận đầu ra cuối. |
| Mục tiêu công việc (đầu ra dùng vào việc gì, ai nhận, thế nào là xong) | Bản nộp lab được người chấm dùng để chấm theo rubric. **Một sản phẩm được coi là xong** khi đã commit lên `main` của fork trước hạn, **mọi số liệu và nhận định truy được về một tệp hoặc nguồn cụ thể**, và đã qua bước tự kiểm của đề. Mục tiêu không phải là "dùng AI nhiều hơn". Nhóm đã dùng AI ở gần như mọi bước rồi; mục tiêu là đầu ra AI được kiểm có chủ đích, có người chịu trách nhiệm. |
| Triệu chứng quan sát được (ai, bước nào, dấu hiệu gì, phạm vi, kỳ quan sát) | **Ở bước soạn nháp sản phẩm từ dữ liệu nguồn (W2), người dùng nhận đầu ra Claude rồi phải tự kiểm lại bằng tay từng số và từng nhận định. Lỗi trong đầu ra AI chỉ được phát hiện khi một người tình cờ tự tính lại hoặc mở lại nguồn; không có bước kiểm chung và không ghi lại được bao nhiêu lỗi đã lọt.** Dấu hiệu đã thấy: (1) trong 4 lab cá nhân Day21–24 của Huy (07–10/12/2026), cả **21/21** mục việc ghi trong `AI_SUPPORT_LOG` đều có AI soạn nháp; **4/21** mục có lỗi nội dung hoặc số liệu do AI tạo ra phải sửa: Day21 đáp án sai ca `A18` và CSV dư dấu phẩy ở `A15`; Day23 ghi nhầm "Có" cho bộ đề, ngưỡng 300.000 đ cho biên quá thấp, bỏ sót tiền làm lại. Cả 4 đều do người tự tính lại hoặc đọc lại nguồn mà phát hiện, không có script kiểm của đề nào bắt được. (2) Ở lab nhóm Day19 (cả nhóm Dai), log ghi **17** mục dùng Claude; có **5/17** mục bản đầu bị bác hoặc phải làm lại, và **1** mục AI tự thêm một câu suy luận mà người được phỏng vấn không nói. *Các con số trên do Huy tự đếm, Nguyên sẽ đếm lại độc lập ở Khối A.* |
| Đơn vị quan sát (một ca là gì) | **Một mục việc có AI hỗ trợ** = một lần giao cho Claude tạo một đầu ra cụ thể để đưa vào bài nộp, tương ứng **một dòng trong `AI_SUPPORT_LOG`** (hoặc bảng "Sử dụng AI" của `TEAM.md`). Một mục được tính là **có lỗi** khi đầu ra AI chứa số, đáp án hoặc nhận định sai hay không có trong nguồn, và người dùng phải sửa nội dung trước khi nộp. Chỉ sửa văn phong hoặc bổ sung ý không tính là lỗi. |
| Quy tắc đưa vào / loại ra | **Đưa vào:** lab K5 có repo trong thư mục làm việc của nhóm, có log AI ghi rõ AI làm gì và người làm gì; tính các mục dùng Claude. **Loại ra:** mục chỉ chạy script kiểm có sẵn của đề mà không có đầu ra AI; mục dùng Antigravity/Gemini; dòng "Không dùng AI". **Không tính trùng:** một lỗi được tính vào mục nơi đầu ra đó được tạo ra (ví dụ lỗi CSV `A15` sinh ở bước dataset của Day21, dù đến bước chấm mới phát hiện). Một mục có nhiều lỗi vẫn tính là 1 mục có lỗi, nhưng ghi số lỗi riêng. |
| Giới hạn dữ liệu | Log do chính người dùng tự ghi, nên có thể ghi thiếu lỗi nhỏ. Mẫu Day21–24 là bài của 1 người, chưa đại diện cho cả nhóm. Log không ghi thời gian kiểm, nên **công sức kiểm đầu ra AI hiện `Chưa đo`**. Toàn bộ dữ liệu là bài lab của chính nhóm, không chứa thông tin của người ngoài. |

### 1.1 Workflow trong phạm vi · *Owner: Tuấn* · P1

> Huy đã đặt tên 3 workflow để thống nhất mã `W#`; Tuấn điền các cột còn lại và sửa tên nếu cần.

| Mã | Tên workflow | Điểm bắt đầu | Đầu vào | Các bước chính hiện tại (AI ở đâu) | Đầu ra và điểm kết thúc | Ngoài phạm vi |
|---|---|---|---|---|---|---|
| W1 | Đọc đề và chia việc | [...] | | | | |
| W2 | Soạn nháp sản phẩm từ dữ liệu nguồn | [...] | | | | |
| W3 | Rà soát và nộp bài | [...] | | | | |

---

## 2. Chẩn đoán · quét năm vùng · *Owner: Nguyên* · C1

| Vùng | Tín hiệu đã thấy | Điều chưa biết | Trạng thái (Có tín hiệu / Chưa thấy / Chưa đủ dữ liệu) |
|---|---|---|---|
| Sẵn sàng | Nhóm 3 người đã có quyền truy cập và dùng Claude (Claude Code + trình duyệt), có repo lab, đề/dataset nguồn, `TEAM.md` và `AI_SUPPORT_LOG`. Mục tiêu hoàn thành đầu ra (truy được nguồn, qua tự kiểm trước commit) đã được chốt ở Mục 1. | Mức độ sẵn sàng tuân thủ quy trình kiểm nguồn của từng thành viên (dữ liệu hiện có chủ yếu từ 4 lab cá nhân của 1 người và 1 lab nhóm Day19); cấu trúc log ở các lab trước chưa đồng nhất. | Chưa đủ dữ liệu |
| Workflow | Claude được dùng ở gần như mọi bước (`21/21` mục Day21–24; `17` mục Day19), nhưng ở `W2` (soạn nháp từ dữ liệu nguồn), đầu ra AI chưa bị buộc gắn tệp/dòng nguồn và chưa có bước kiểm chéo trước `W3` (rà soát và nộp bài). Lỗi chỉ lộ ra khi tự tính lại hoặc mở lại nguồn. | Thời gian thực tế tốn cho việc tự tính lại/sửa lỗi và tần suất phải quay lại sửa ở `W3` chưa được ghi trong log. | Có tín hiệu |
| Con người | Cả nhóm đã dùng Claude thường xuyên nên không thiếu động lực tiếp cận công cụ. Tuy nhiên `TEAM.md` và `AI_SUPPORT_LOG` chưa chỉ định rõ người kiểm chéo đầu ra AI của từng phần, nên việc rà soát phụ thuộc hoàn toàn vào ý thức tự kiểm của người soạn. | Kỹ năng đặt ràng buộc trích nguồn trong prompt và thói quen đối chiếu nguồn của từng thành viên (chưa khảo sát đủ cả 3 người). | Chưa đủ dữ liệu |
| Tin cậy | Ở 4 lab cá nhân Day21–24 (1 người): `4/21` mục (`19,0%`) có lỗi nội dung/số liệu do AI tạo (Day21 sai đáp án ca `A18`, CSV dư dấu phẩy `A15`; Day23 ghi nhầm "Có" cho bộ đề, ngưỡng 300.000 đ quá thấp, bỏ sót tiền làm lại) và không script kiểm nào của đề bắt được. Ở lab nhóm Day19: `5/17` mục (`29,4%`) bản đầu bị bác/làm lại, gồm `1` mục AI tự thêm câu suy luận không có trong nguồn phỏng vấn. | Bao nhiêu lỗi không truy được nguồn đã lọt qua bước nộp bài ở các lab trước (do trước Day26 chưa có bước phản biện chéo). | Có tín hiệu |
| Đo lường | `AI_SUPPORT_LOG` hiện chỉ ghi "AI làm gì, người làm gì" (đo mức độ sử dụng), chưa có trường ghi số lỗi phát hiện, nguồn đối chiếu, người kiểm và thời gian kiểm. Cả số lỗi sót lại trong bản nộp (`M2`) và công sức kiểm đầu ra AI đều đang `Chưa đo`. | Tỷ lệ lỗi thực tế trên mẫu đủ cả 3 người (mẫu Day21–24 mới do 1 người tự đếm và chưa có người thứ hai đếm lại độc lập). | Có tín hiệu |

---

## 3. Khối A · Chẩn đoán và can thiệp · *Owner: Nguyên (A, bằng chứng, framework) + Tuấn (can thiệp, nối M#)* · C2, C3, D1

| A# | Triệu chứng · vùng · W# | Bằng chứng (phép đo/quan sát, phạm vi, mẫu số, hạn chế) | Nguyên nhân gốc (chỗ chưa chắc) | Framework và kết quả ảnh hưởng thiết kế | Can thiệp chính · owner · dấu hiệu hoàn thành | Chỉ số liên kết (M#) |
|---|---|---|---|---|---|---|
| A1 | Ở `W2`, người dùng nhận đầu ra Claude phải tự kiểm tay từng số và nhận định; lỗi chỉ lộ ra tình cờ khi tự tính lại hoặc mở lại nguồn · **Tin cậy** · `W2` → `W3` | Đếm trên `AI_SUPPORT_LOG` của chính nhóm: (1) 4 lab cá nhân Day21–24 (07–10/12/2026, 1 người tự đếm): **4/21 mục (19,0%)** có lỗi nội dung/số liệu do AI tạo (Day21 sai `A18`, dư dấu phẩy CSV `A15`; Day23 nhầm "Có" bộ đề, ngưỡng 300.000 đ quá thấp, sót tiền làm lại), 0 lỗi bị script của đề bắt; (2) Lab nhóm Day19: **5/17 mục (29,4%)** bản đầu bị bác/làm lại, gồm 1 mục AI tự thêm suy luận ngoài nguồn phỏng vấn. *Hạn chế:* 1 người tự đếm, chưa kiểm chéo độc lập; log tự ghi có thể sót lỗi nhỏ; Day21–24 chỉ đại diện 1 người. | Thiếu **lớp kiểm soát và quy trình bàn giao bắt buộc** trong `W2`: đầu ra Claude không bị buộc kèm tệp/dòng nguồn trước khi chuyển sang `W3`, và chưa phân công người thứ hai kiểm chéo theo tiêu chí cố định nên chất lượng phụ thuộc vào việc người soạn có tự rà hay không. *Chưa chắc:* tỷ trọng lỗi do prompt thiếu ràng buộc nguồn so với do người soạn bỏ qua đối chiếu. | **Chuỗi kiểm soát tin cậy** (trước – trong – sau khi AI tạo đầu ra). *Ảnh hưởng thiết kế:* thêm 3 điểm chặn vào luồng TO-BE: (1) khóa nguồn được phép dùng trước khi giao AI; (2) bắt buộc gắn tệp/dòng nguồn cho mọi số liệu và nhận định khi nhận đầu ra; (3) phân công người khác kiểm chéo trước khi commit ở `W3`, kèm đường lui tự tính lại khi AI thiếu căn cứ. | [Chờ Tuấn chốt theo TO-BE mục 4] | [Chờ Tuấn nối M#] |
| A2 | Không ghi nhận được bao nhiêu lỗi đã lọt qua bước nộp bài hoặc tốn bao nhiêu công sức kiểm lại đầu ra Claude · **Đo lường** · `W2`, `W3` | Rà cấu trúc `AI_SUPPORT_LOG` của 5 lab gần nhất (Day19 và Day21–24): **0/5 lab** có trường ghi số lỗi phát hiện được, nguồn đối chiếu, người kiểm chéo hoặc thời gian kiểm; log chỉ ghi mô tả "AI làm gì, người làm gì". Vì vậy `M2` (lỗi sót lại sau commit) và công sức kiểm đầu ra AI đều đang `Chưa đo`. *Hạn chế:* chưa biết tỷ lệ lỗi thực tế đã lọt vào bản nộp ở các lab trước. | Hệ thống ghi nhận hiện tại chỉ đo **mức độ sử dụng** thay vì **chất lượng đầu ra AI và hiệu quả chặn lỗi của quy trình**, khiến nhóm không có baseline `M2` và thiếu tín hiệu kích hoạt sửa luồng kịp thời. *Chưa chắc:* việc thêm trường ghi lỗi và thời gian kiểm có làm tăng thao tác khiến thành viên bỏ ghi ở các lab bận hay không. | **Chỉ số và mốc quyết định** (tách 2 cấp: cấp sản phẩm vs. cấp workflow; tách đầu ra AI thô với đầu ra đã qua người kiểm). *Ảnh hưởng thiết kế:* bổ sung cột `lỗi phát hiện / người kiểm / tệp nguồn` vào mẫu log nhóm, tách `M1` (chất lượng đầu ra thô ở `W2`) khỏi `M2` (lỗi sót lại sau kiểm chéo ở `W3`) để làm điều kiện kích hoạt nhánh Dừng/Sửa/Tiếp tục ở Mục 7. | [Chờ Tuấn chốt theo TO-BE mục 4] | [Chờ Tuấn nối M#] |

---

## 4. Workflow trước / sau · *Owner: Tuấn* · T1, T2

### 4.1 AS-IS và TO-BE

| Mục so sánh | AS-IS · trước can thiệp | TO-BE · sau can thiệp |
|---|---|---|
| Bắt đầu, kết thúc | | |
| Từng bước (ai nhận, xử lý, kiểm tra, gửi) | | |
| Phân công người–AI (Just Me / Delegated / Automated) | | |
| Bàn giao (điều kiện, người chuyển, người nhận, thông tin tối thiểu, hạn, quá hạn) | | |
| Đường lui (AI thiếu căn cứ / không truy cập / trả sai) | | |

### 4.2 Kiểm soát ở ba thời điểm

| Thời điểm | Cơ chế | Owner | Dấu hiệu theo dõi |
|---|---|---|---|
| Trước khi AI xử lý | | | |
| Khi có đầu ra AI | | | |
| Sau khi dùng đầu ra | | | |

---

## 5. Khối B · Đo lường và quyết định · *Owner: Nguyên* · D2

> Tối thiểu 1 chỉ số cấp sản phẩm + 1 chỉ số cấp workflow.

| M# | Cấp | Định nghĩa | Công thức · đơn vị (tử/mẫu số, trung vị/trung bình) | Baseline (giá trị, kỳ đo) hoặc kế hoạch đo | Target · ngưỡng kích hoạt | Dữ liệu đo (nguồn, trường, tần suất) | Owner | Hành động nếu xấu |
|---|---|---|---|---|---|---|---|---|
| M1 | Sản phẩm | Tỷ lệ mục việc có đầu ra Claude đạt kiểm tra nguồn ngay lần đầu (đầu ra AI thô ở `W2` không chứa số liệu, đáp án hoặc nhận định sai/không có trong nguồn). | `(Số mục việc dùng Claude không có lỗi nội dung/nguồn ÷ Tổng số mục việc dùng Claude hợp lệ) × 100%` (theo đơn vị quan sát Mục 1; mẫu số = 0 ghi `N/A`, không tính 0%). | **17/21 = 81,0%** (4 lab cá nhân Day21–24, 07–10/12/2026, 1 người tự đếm). **Kế hoạch đo lại:** Nguyên đếm lại độc lập 21 mục Day21–24 và 17 mục Day19 vào **13/12/2026**; từ lab kế tiếp (14/12/2026) đo cộng dồn cả 3 thành viên. | **Target:** `≥ 90%` trên cộng dồn `≥ 20` mục của cả 3 người. **Kích hoạt Sửa:** `< 90%` hoặc chưa đủ 20 mục từ cả 3 người. | `AI_SUPPORT_LOG` (hoặc bảng Sử dụng AI trong `TEAM.md`), trường: `mã mục`, `công cụ`, `tệp nguồn`, `số lỗi trước kiểm chéo`; ghi theo từng mục và tổng hợp cuối mỗi lab. | **Nguyên** (tổng hợp, kiểm tra cách đếm) | Nếu `< 90%`: Nguyên phân loại lỗi (tính sai số, sai nguồn, AI tự thêm ý); Tuấn siết bước kiểm ở `W2` đúng loại lỗi đó; nếu 3 lab liên tiếp vẫn `< 90%`, Huy chốt thu hẹp phạm vi Claude ở `W2` về chỉ soạn khung, số liệu do người tính. |
| M2 | Workflow | Số lỗi số liệu hoặc nhận định không truy được nguồn còn sót lại trong bản đã commit trên `main` (do người thứ hai phát hiện khi phản biện chéo ở `W3` hoặc sau nộp). | `Tổng số lỗi số liệu/nhận định không truy được nguồn phát hiện trên bản đã commit / mỗi lab` (đơn vị: `lỗi/lab`; tách riêng lỗi phát hiện trước nộp LMS và lỗi lọt vào bản đã nộp LMS). | **`Chưa đo`** (trước Day26 chưa có bước phản biện chéo). **Kế hoạch đo:** áp dụng kiểm chéo từ lab kế tiếp (**14/12/2026**); người phản biện được phân công trong `TEAM.md` kiểm mẫu (hoặc 100% nếu lab trước có lỗi) và ghi số lỗi trước/sau nộp. | **Target:** `0 lỗi/lab` ở 2 lab nhóm liên tiếp. **Kích hoạt Sửa:** `M2 > 0` (trước nộp LMS). **Kích hoạt Dừng:** `≥ 1` lỗi lọt vào bản đã nộp LMS. | Bảng rà soát / `AI_SUPPORT_LOG` thêm trường `người kiểm chéo`, `lỗi sót sau commit`, `thời điểm phát hiện` + lịch sử commit GitHub; đo cuối mỗi lab (trước và sau nộp). | **Huy** (phân công kiểm chéo, ghi `M2`) · **Nguyên** (rà định kỳ) | Nếu `M2 > 0` trước nộp LMS: sửa ngay trước khi nộp và lab sau người phản biện kiểm **100% số liệu** thay vì kiểm mẫu. Nếu lỗi lọt vào bản nộp LMS: kích hoạt **Dừng** ngay (ngưng dùng Claude tạo số liệu/nhận định ở phần lỗi, người phụ trách làm lại, ghi sự cố vào log). |

---

## 6. Lộ trình 30–60–90 ngày · *Owner: Tuấn* · T3

| Chặng | Việc phải xong | Người phụ trách | Dữ liệu cần xem (M#) | Điều kiện qua mốc | Nếu không qua |
|---|---|---|---|---|---|
| 0–30 ngày | | | | | |
| 31–60 ngày | | | | | |
| 61–90 ngày | | | | | |

---

## 7. Mốc quyết định Tiếp tục / Sửa / Dừng · *Owner: Huy* · D3

**Đối tượng của quyết định:** cách dùng Claude theo luồng TO-BE ở W2 (mục 4), không phải việc có dùng AI hay không.

**Chỉ số dùng để quyết định.** Huy đề xuất định nghĩa dưới đây để thống nhất mã; Nguyên chốt công thức, nguồn và owner ở Khối B, nếu đổi ngưỡng thì sửa luôn bảng này.
- `M1` · cấp sản phẩm: **tỷ lệ mục việc có đầu ra Claude đạt kiểm tra nguồn ngay lần đầu** = số mục không có lỗi / tổng số mục, theo đơn vị quan sát ở mục 1. Baseline **17/21 = 81,0%** (Day21–24, 1 người, Huy tự đếm, chờ Nguyên đếm lại).
- `M2` · cấp workflow: **số lỗi số liệu hoặc nhận định không truy được nguồn còn sót lại trong bản đã commit**, do người thứ hai phát hiện khi phản biện chéo, tính trên mỗi lab. Baseline **`Chưa đo`**: trước Day26 chưa lab nào có bước kiểm chéo, nên không biết đã sót bao nhiêu.

**Thứ tự áp dụng:** xét Dừng trước, rồi Sửa, cuối cùng mới đến Tiếp tục. Tiếp tục dùng luồng mới trong nhóm khác với mở rộng ra ngoài nhóm.

| Quyết định | Chỉ số / sự cố kích hoạt | Kỳ đo / thời điểm | Hành động | Người thực hiện | Mốc kiểm tra lại |
|---|---|---|---|---|---|
| **Dừng** (ưu tiên 1) | Bất kỳ sự cố nào sau đây: (a) một số liệu hay nhận định do AI tạo, không có nguồn, đã lọt vào bản **đã nộp LMS** và bị người chấm hoặc nhóm phát hiện; (b) AI tạo phỏng vấn, log hoặc kết quả rồi được trình bày như dữ liệu thật (trái `RULES.md`); (c) dữ liệu cá nhân hoặc khóa bí mật bị đưa lên repo Public | Ngay khi phát hiện, không chờ kỳ đo | Dừng dùng Claude để **tạo số liệu và nhận định** ở phần bị lỗi, chỉ dùng để dựng khung và soát chính tả; người phụ trách tự làm lại phần đó; ghi sự cố vào log; nếu là (c) thì gỡ khỏi repo và báo người có trách nhiệm | Nhóm trưởng của lab đó quyết định; người phụ trách phần bị lỗi làm lại | Sau 2 lab liên tiếp không có sự cố mới thì mới cho dùng lại Claude ở phần đó, theo luồng TO-BE |
| **Sửa** (ưu tiên 2) | `M1` < 90% **hoặc** `M2` > 0 ở bất kỳ lab nào, **hoặc** cộng dồn chưa đủ 20 mục việc từ cả 3 người (chưa đủ bằng chứng) | Sau mỗi lab; tổng hợp ở các mốc 30/60/90 (mục 6) | Giữ luồng TO-BE nhưng sửa đúng chỗ hỏng: mục nào có lỗi thì xem lỗi rơi vào loại nào (số tính sai, nguồn sai, AI tự thêm ý), rồi thêm hoặc siết bước kiểm cho loại đó; nếu `M2` > 0 thì lab sau người phản biện kiểm 100% số liệu thay vì kiểm mẫu | Nguyên phân loại lỗi; Tuấn sửa luồng; Huy chốt | Lab kế tiếp; nếu 3 lab liên tiếp vẫn ở nhánh Sửa thì thu hẹp phạm vi AI ở W2 về chỉ soạn khung, số liệu do người tính |
| **Tiếp tục** (ưu tiên 3) | `M1` ≥ 90% tính trên ≥ 20 mục của cả 3 người **và** `M2` = 0 ở 2 lab nhóm liên tiếp | Mốc 30 ngày (mục 6) trở đi | Giữ luồng TO-BE làm cách làm mặc định của nhóm cho mọi lab; tiếp tục đo `M1`, `M2` mỗi lab; chỉ chia sẻ cách làm cho nhóm khác sau khi đạt liên tục đến mốc 60 ngày | Huy | Mỗi mốc 30/60/90 |

**Khi chỉ số trái chiều:** `M2` (lỗi sót lại trong bản nộp) được ưu tiên hơn `M1`, và cả hai được ưu tiên hơn tốc độ làm bài hay số lượt dùng AI. Ví dụ, `M1` đạt 95% nhưng có 1 lỗi sót trong bản commit thì vẫn xếp vào **Sửa**. Ngược lại, `M1` chỉ 85% nhưng mọi lỗi đều bị chặn trước khi commit (`M2` = 0) thì vẫn **Sửa** để giảm công kiểm, nhưng không xếp vào Dừng. Nếu luồng mới làm bài chậm hơn mà lỗi sót giảm, nhóm chấp nhận chậm hơn; khi thời gian kiểm đã đo được thì Nguyên bổ sung ngưỡng thời gian vào Khối B.
