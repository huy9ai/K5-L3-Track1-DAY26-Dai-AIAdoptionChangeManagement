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

| Mã | Tên workflow | Điểm bắt đầu | Đầu vào | Các bước chính hiện tại (AI ở đâu) | Đầu ra và điểm kết thúc | Ngoài phạm vi |
|---|---|---|---|---|---|---|
| W1 | Đọc đề và chia việc | Lớp công bố repo đề; nhóm trưởng (lab nhóm) hoặc người làm bài (lab cá nhân) nhận đầu tiên | README, rubric, hướng dẫn nộp của đề; tình huống nhóm được phép dùng | 1. Claude đọc đề, liệt kê việc phải làm và tệp phải nộp. 2. Người chọn tình huống và phạm vi. 3. Nhóm trưởng chia phần, ghi vào `TEAM.md` hoặc bảng phân công | Danh sách việc có người nhận, mỗi việc gắn với tệp phải nộp. Xong khi mọi thành viên biết phần của mình | Đề chưa rõ hoặc tự mâu thuẫn: hỏi người hướng dẫn, không để Claude tự quyết cách hiểu |
| W2 | Soạn nháp sản phẩm từ dữ liệu nguồn | Một người bắt đầu phần việc mình nhận ở W1 | Dữ liệu của đề, kết quả lab trước, ghi chép của chính người làm; chỉ dùng tệp được phép đưa vào repo Public | 1. Người giao việc cho Claude. 2. Claude đọc nguồn, tính số, viết nháp. 3. **Người tự kiểm theo cách riêng, có lần tính lại bằng tay, có lần log không ghi đã kiểm bằng cách nào (bước bị nghẽn).** 4. Người sửa rồi ghi một dòng vào log AI | Bản nháp của một mục việc trong repo. Xong khi người phụ trách chấp nhận số và nhận định trong đó | Phỏng vấn, quan sát, kết quả thử với người thật: người tự làm, Claude chỉ sắp xếp ghi chép đã có |
| W3 | Rà soát và nộp bài | Các phần của W2 đã được đẩy lên repo | Các tệp sản phẩm, rubric, checklist nộp | 1. Người hoặc Claude rà theo rubric; chạy script kiểm của đề nếu có. 2. Nhóm trưởng gộp các phần vào `main`. 3. Mở link kiểm quyền xem. 4. Nộp trên LMS | Bản trên `main` trước hạn và link đã nộp trên LMS | Sửa bài sau hạn: làm theo `RULES.md` của từng lab |

---

## 2. Chẩn đoán · quét năm vùng · *Owner: Nguyên* · C1

| Vùng | Tín hiệu đã thấy | Điều chưa biết | Trạng thái (Có tín hiệu / Chưa thấy / Chưa đủ dữ liệu) |
|---|---|---|---|
| Sẵn sàng | | | |
| Workflow | | | |
| Con người | | | |
| Tin cậy | | | |
| Đo lường | | | |

---

## 3. Khối A · Chẩn đoán và can thiệp · *Owner: Nguyên (A, bằng chứng, framework) + Tuấn (can thiệp, nối M#)* · C2, C3, D1

| A# | Triệu chứng · vùng · W# | Bằng chứng (phép đo/quan sát, phạm vi, mẫu số, hạn chế) | Nguyên nhân gốc (chỗ chưa chắc) | Framework và kết quả ảnh hưởng thiết kế | Can thiệp chính · owner · dấu hiệu hoàn thành | Chỉ số liên kết (M#) |
|---|---|---|---|---|---|---|
| A1 | | | | | **Đổi bước kiểm ở W2.** (1) Claude phải ghi tệp nguồn cạnh mỗi số và nhận định; thiếu nguồn thì chưa được nhận. (2) Người soạn mở nguồn, kiểm hết. (3) Một người khác, có tên trong `TEAM.md`, kiểm chéo trước khi gộp vào `main`. **Owner:** Tuấn giữ luồng; nhóm trưởng của lab chỉ định người kiểm. **Hoàn thành khi:** một lab nhóm có 100% phần ghi tên người kiểm và đã được kiểm trước khi gộp | `M1` (bắt buộc ghi nguồn làm nháp đúng hơn ngay lần đầu), `M2` (kiểm chéo cho biết người soạn còn để sót bao nhiêu lỗi) |
| A2 | | | | | **Đổi mẫu log AI ở W2.** Thêm bốn cột: nguồn, lỗi phát hiện (không có thì ghi 0), người kiểm, số phút kiểm. Ghi ngay khi kiểm xong một mục, không gom cuối ngày. **Owner:** Tuấn. **Hoàn thành khi:** một lab có 100% mục dùng Claude điền đủ bốn cột, của cả 3 người | `M1` (có số lỗi của cả 3 người thay vì 1 người), `M2` (chuyển từ `Chưa đo` sang có số) |

---

## 4. Workflow trước / sau · *Owner: Tuấn* · T1, T2

Đơn vị so sánh giữ nguyên ở cả hai cột: **một mục việc có AI hỗ trợ** (mục 1). Thay đổi chính nằm ở W2. W1 và W3 chỉ đổi những chỗ cần để W2 có người kiểm và còn đủ giờ để sửa.

### 4.1 AS-IS và TO-BE

| Mục so sánh | AS-IS · trước can thiệp | TO-BE · sau can thiệp |
|---|---|---|
| Bắt đầu, kết thúc | Bắt đầu khi người phụ trách giao việc cho Claude. Kết thúc khi chính người đó thấy ổn và đưa vào bài | Cùng điểm bắt đầu. Kết thúc khi mục việc đã qua kiểm chéo và nằm trên `main`. Điểm kết thúc lùi lại một bước vì trước đây không có bước kiểm chéo. Để so trước/sau, `M1` vẫn tính lỗi ngay trên nháp đầu tiên của Claude, như cách đếm cũ |
| W1 · Đọc đề và chia việc | Claude đọc đề và liệt kê việc; người chốt phạm vi và chia phần. `TEAM.md` ghi ai làm phần nào, không ghi ai kiểm. Ở Day21 của Tuấn, Claude tóm tắt đề nhưng đến khi có kết quả mới phát hiện bài lệch đề 3 chỗ | Claude liệt kê việc **kèm câu gốc trong đề**. Người nhận phần nào đọc lại đúng mục đề và rubric của phần đó trước khi giao việc. `TEAM.md` có thêm cột **Người kiểm**, khác người soạn |
| W2 · Soạn nháp | Claude đọc nguồn, tính số, viết nháp. Người kiểm theo cách riêng: Day24 của Tuấn ghi rõ phép tính tay, còn Day23 chỉ ghi "kiểm lại toàn bộ, không cần sửa" nên không biết đã kiểm gì | 1. Người giao việc, chỉ rõ tệp nguồn được dùng. 2. Claude viết nháp, ghi tệp nguồn cạnh từng số và nhận định; chỗ không có nguồn ghi `Chưa có nguồn`. 3. Người soạn mở nguồn, tính lại từng số, xóa nhận định không có nguồn. 4. Người soạn ghi log đủ bốn cột mới rồi đẩy lên **nhánh riêng**. 5. Người kiểm chéo kiểm và ghi số lỗi tìm thấy (`M2`). 6. Người soạn sửa hết lỗi |
| W3 · Rà soát và nộp | Nhóm trưởng gộp các phần rồi nộp. Không có giờ chốt cho việc gửi phần và gộp phần | Nhóm trưởng chỉ gộp phần đã có xác nhận của người kiểm. Có giờ chốt cho từng chặng (xem dòng Bàn giao). Claude rà thiếu mục theo rubric; nhóm trưởng mở link và nộp |
| Phân công người–AI (Mollick) | Không quy định. Claude làm được bước nào thì giao bước đó, kể cả tự chấm lại đầu ra của mình. Ở Day21 của Tuấn, phần "chấm tay 8 ca" để kiểm Giám khảo AI cũng do AI làm | **Just Me** (người làm): chọn tình huống, chốt ngưỡng và quyết định, phỏng vấn và quan sát, kiểm số với nguồn, kiểm chéo, duyệt gộp, nộp bài. **Delegated** (Claude làm, người kiểm): liệt kê việc từ đề, tính số, viết nháp, rà thiếu mục. **Automated** (tự chạy): script kiểm của đề, dựng bảng và sửa chính tả. Nhóm này rủi ro thấp vì không đổi số hay ý; người soạn xem lại phần thay đổi trước khi commit, sai thì quay về commit trước |
| Ranh giới giải thích | Không ghi ở đâu | Claude không được làm người kiểm cuối cho đầu ra của chính Claude. Claude có thể chỉ ra chỗ nghi sai, nhưng người phải mở nguồn rồi mới đánh dấu đạt, vì số viết sai vẫn đọc rất trôi |
| Bàn giao | Người soạn báo đã xong. Không quy định ai nhận, cần gửi gì, hạn trả lời | **Kích hoạt:** người soạn đã tự kiểm và đẩy nhánh. **Người chuyển:** người soạn. **Người nhận:** người kiểm ghi trong `TEAM.md`. **Thông tin tối thiểu:** link nhánh, dòng log đủ bốn cột, danh sách chỗ chưa chắc. **Hạn:** gửi lúc 20:00, người kiểm trả lời trong 60 phút, nhóm trưởng gộp lúc 22:30. Mỗi mốc được trễ tối đa 30 phút, nên muộn nhất là gửi 20:30, kiểm xong 22:00, gộp 23:00. Mốc 23:00 không lùi thêm, để còn giờ mở link và nộp trước 23:59. **Quá hạn (trễ hơn 30 phút):** người soạn báo nhóm trưởng; nhóm trưởng tự kiểm hoặc giao người còn lại, xong trong 30 phút |
| Đường lui | Mỗi người tự xử lý khi gặp | **Thiếu căn cứ:** ghi `Chưa đo` kèm cách đo, hoặc bỏ câu đó. **Claude không truy cập được nguồn:** người tự mở nguồn và tự điền, không để Claude đoán. **Claude trả sai:** người soạn sửa theo nguồn và ghi vào log; sai lần thứ hai ở cùng loại số thì người tự tính phần đó đến hết lab. **Claude ngừng hoạt động:** làm tay theo khung của đề |

**Phạm vi kiểm chéo.** Người kiểm xem 100% số dùng để kết luận, cộng 5 số hoặc nhận định khác chọn ngẫu nhiên; phần nào có ít hơn 5 thì kiểm hết. Nếu lab trước có `M2` > 0 thì lab sau kiểm 100%, theo luật ở mục 7. Nhóm trưởng cũng có người kiểm phần của mình. Với lab cá nhân, người soạn vẫn kiểm 100% và ghi log; chỉ nhờ người thứ hai khi đề cho phép, và `M2` chỉ tính trên lab nhóm.

**Ba ca đi qua luồng mới**

| Ca | Ví dụ | Luồng mới xử lý thế nào | Ai quyết định |
|---|---|---|---|
| Ca chuẩn | Claude cộng số từ một tệp dữ liệu của đề | Có tệp nguồn → người soạn tính lại thấy khớp → log ghi 0 lỗi → kiểm chéo → gộp | Người kiểm xác nhận, nhóm trưởng gộp |
| Ca thiếu dữ liệu | Cần số phút kiểm đầu ra AI nhưng log cũ không ghi | Claude ghi `Chưa có nguồn` → người soạn đổi thành `Chưa đo`, kèm người đo, cách đo, ngày đo. Không ước lượng rồi ghi như số thật | Người soạn; không thống nhất được thì chuyển nhóm trưởng |
| Ca AI sai nhưng nghe hợp lý | Day24 của Tuấn: slide do Claude viết ghi chi phí làm lại chiếm "gần một nửa", tính lại là 1.887 ÷ 3.668 = 51% | Người soạn tính lại từ tệp nguồn, sửa thành "hơn một nửa", ghi 1 lỗi vào log. Nếu người soạn bỏ sót thì người kiểm chéo bắt ở nhánh và tính vào `M2` | Người soạn sửa; người kiểm xác nhận lại |

### 4.2 Kiểm soát ở ba thời điểm

| Thời điểm | Cơ chế | Owner | Dấu hiệu theo dõi |
|---|---|---|---|
| Trước khi AI xử lý | Người soạn ghi rõ tệp nguồn Claude được dùng và kiểm đó là bản mới nhất (`git pull` trước khi bắt đầu). Không đưa tên người ngoài nhóm, dữ liệu cá nhân, khóa bí mật vào. Chưa có nguồn thì chưa giao Claude tính số | Người soạn phần đó | Cột "nguồn" trong log; mục nào để trống thì chưa được chuyển sang kiểm chéo |
| Khi có đầu ra AI | Số hoặc nhận định không có nguồn thì bị chặn, dù nghe hợp lý. Người soạn mở nguồn tính lại, sau đó người thứ hai kiểm chéo trên nhánh. Chưa có xác nhận của người kiểm thì không gộp vào `main` | Người soạn, rồi người kiểm chéo ghi trong `TEAM.md` | `M1`, `M2`; số phần gộp vào `main` mà thiếu xác nhận (phải bằng 0) |
| Sau khi dùng đầu ra | Ai phát hiện lỗi sau khi gộp hoặc nộp thì báo trong nhóm chat và ghi vào log. Người soạn sửa trong ngày; nếu đã qua hạn nộp thì ghi rõ tệp và thời điểm sửa. Cùng một loại lỗi xuất hiện ở 2 lab thì tắt Claude ở bước tạo ra lỗi đó, người làm tay đến khi sửa xong luồng. Lỗi đã lọt vào bản nộp LMS thì áp dụng luật **Dừng** ở mục 7 | Nguyên phân loại và đóng lỗi; nhóm trưởng của lab quyết định tắt bước | Số lỗi chưa đóng; loại lỗi lặp lại qua các lab |

---

## 5. Khối B · Đo lường và quyết định · *Owner: Nguyên* · D2

> Tối thiểu 1 chỉ số cấp sản phẩm + 1 chỉ số cấp workflow.

| M# | Cấp | Định nghĩa | Công thức · đơn vị (tử/mẫu số, trung vị/trung bình) | Baseline (giá trị, kỳ đo) hoặc kế hoạch đo | Target · ngưỡng kích hoạt | Dữ liệu đo (nguồn, trường, tần suất) | Owner | Hành động nếu xấu |
|---|---|---|---|---|---|---|---|---|
| M1 | Sản phẩm | | | | | | | |
| M2 | Workflow | | | | | | | |

---

## 6. Lộ trình 30–60–90 ngày · *Owner: Tuấn* · T3

Ngày bắt đầu là 12/12/2026. Huy quyết định ở cả ba mốc, theo luật ở mục 7.

| Chặng | Việc phải xong | Người phụ trách | Dữ liệu cần xem (M#) | Điều kiện qua mốc | Nếu không qua |
|---|---|---|---|---|---|
| **0–30 ngày** · đến 11/01/2027 · đo được và chạy thử | Đếm lại `M1` (13/12). Đưa mẫu log bốn cột vào dùng (14/12). Thêm cột Người kiểm vào `TEAM.md` (14/12). Chạy luồng mới ở mọi lab kể từ lab kế tiếp | Nguyên đếm lại; Tuấn làm mẫu log và giữ luồng; Huy chỉ định người kiểm | `M1` của cả 3 người; `M2` lần đầu; số phút kiểm mỗi mục (lần đo đầu tiên, dùng làm baseline) | Có ≥ 20 mục từ cả 3 người với log đủ bốn cột; `M2` đã đo ở ≥ 1 lab nhóm; không có phần nào gộp vào `main` mà thiếu người kiểm | Chưa đánh giá tốt hay xấu vì thiếu dữ liệu: xếp vào **Sửa**, Tuấn hỏi từng người vướng ở bước nào rồi rút gọn mẫu log, chạy lại ở lab kế tiếp |
| **31–60 ngày** · đến 10/02/2027 · chất lượng và thói quen | Xếp các lỗi đã ghi thành nhóm: tính sai, sai nguồn, AI tự thêm ý. Sửa bước kiểm cho nhóm lỗi gặp nhiều nhất. Đổi vòng người kiểm để ai cũng từng kiểm | Nguyên phân loại lỗi; Tuấn sửa luồng | `M1`, `M2`; số mục thiếu cột trong log | `M1` ≥ 90% trên ≥ 20 mục mới của cả 3 người **và** `M2` = 0 ở 2 lab nhóm liên tiếp. Nghỉ Tết (mùng 1 là 06/02/2027) mà chưa đủ 2 lab nhóm thì ghi chưa đủ bằng chứng, không tính là qua | **Sửa:** lab sau kiểm chéo 100%. Nếu 3 lab liên tiếp vẫn ở Sửa thì Claude chỉ soạn khung, người tự tính số |
| **61–90 ngày** · đến 12/03/2027 · giữ được và chia sẻ | Viết hướng dẫn một trang về luồng và mẫu log. Chốt người giữ luồng và người thay khi vắng. Chạy liên tục đến hết chặng | Tuấn viết hướng dẫn; Huy chốt người giữ luồng | `M1`, `M2` của mọi lab trong chặng; số phút kiểm so với baseline ở mốc 30 ngày | `M1` ≥ 90% và `M2` = 0 ở mọi lab nhóm trong chặng, không có sự cố Dừng, có người giữ luồng. Đạt thì mới chia sẻ cho nhóm khác | Không chia sẻ ra ngoài. `M1` hoặc `M2` chưa đạt thì về **Sửa**; có sự cố thì **Dừng** theo mục 7. Nếu số phút kiểm tăng so với baseline nhưng lỗi vẫn bằng 0 thì giữ luồng và bớt kiểm ở loại mục chưa từng có lỗi |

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
