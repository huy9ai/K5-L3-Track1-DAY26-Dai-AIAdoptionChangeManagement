# Memo quyết định · Nhóm Dai · *Owner: Huy*

**Gửi:** nhóm Dai (3 học viên K5 · Track 1) · **Ngày:** 12/12/2026 · **Phạm vi:** cách nhóm dùng Claude để soạn nháp sản phẩm lab (W2)

**Quyết định: SỬA.** Đây là **đề xuất có điều kiện**, chưa phải kết luận từ dữ liệu sau can thiệp. Luồng mới chưa chạy, baseline `M1` = 75,0% đang dưới ngưỡng 90%, còn `M2` chưa đo. Nhóm giữ cách dùng Claude, nhưng đổi cách kiểm đầu ra theo luồng TO-BE, rồi đo lại ở mốc 30 ngày.

## 1. Triệu chứng và nguyên nhân

Nhóm đã dùng Claude ở gần như mọi bước làm lab: 12/12 mục việc trong 2 lab cá nhân Day23–24 của Huy, và 17 mục của Tuấn ở lab nhóm Day19. Như vậy vấn đề không nằm ở mức độ sử dụng. Vấn đề nằm ở **W2 · Soạn nháp sản phẩm từ dữ liệu nguồn**: người dùng phải tự kiểm lại bằng tay từng số và từng nhận định Claude đưa ra, và lỗi chỉ lộ ra khi có người tình cờ tự tính lại. Hai nguyên nhân gốc đã chốt ở Khối A:
- `A1` · vùng Tin cậy (`W2 → W3`): thiếu lớp kiểm soát và quy trình bàn giao bắt buộc (đầu ra Claude không bị buộc kèm tệp/dòng nguồn trước khi chuyển sang `W3`, và chưa phân công người thứ hai kiểm chéo theo tiêu chí cố định), nên chất lượng phụ thuộc vào việc người soạn có tự rà lại hay không.
- `A2` · vùng Đo lường (`W2, W3`): log AI của 3 lab có dùng Claude (Day19, Day23, Day24) chỉ đo mức độ sử dụng ("AI làm gì, người làm gì") thay vì chất lượng đầu ra và hiệu quả chặn lỗi. Việc kiểm chỉ được ghi bằng chữ tự do; **0/3** lab có cột riêng cho số lỗi phát hiện, người kiểm và số phút kiểm, nên không biết bao nhiêu lỗi đã lọt vào bản nộp (`M2` = `Chưa đo`).

## 2. Bằng chứng và framework

Bằng chứng đi trước. Ở Day23–24 (log ghi rõ dùng Claude Code) có **3/12** mục việc chứa lỗi nội dung hoặc số liệu do Claude tạo, mỗi mục 1 lỗi, đều ở Day23: ghi nhầm "Có" cho bộ đề, đặt ngưỡng 300.000 đ khiến biên quá thấp, bỏ sót tiền làm lại. Day21–22 dùng công cụ AI khác nên không tính.

**Cả 3 lỗi đều do người tự tính lại hoặc đọc lại nguồn mà phát hiện**; không script kiểm có sẵn nào của đề bắt được lỗi nào trong số đó. Ở Day19, 17 mục dùng Claude đều của Tuấn; có 5/17 mục bản đầu bị bác hoặc phải làm lại, và 1 mục AI tự thêm một câu suy luận mà người được phỏng vấn không nói. Các số này do Huy tự đếm trên log của chính nhóm, chưa có người đếm lại và chưa đo thời gian kiểm. **Framework và tác động thiết kế:** (1) **Chuỗi kiểm soát tin cậy** (trước – trong – sau) cho `A1` dẫn tới thiết kế 3 điểm chặn trong `W2`: khóa nguồn được phép dùng trước khi giao AI, bắt buộc gắn tệp/dòng nguồn vào đầu ra, và phân công người khác kiểm chéo trước khi gộp vào `main`; (2) **Chỉ số và mốc quyết định** cho `A2` dẫn tới thiết kế mẫu log 4 cột mới và tách `M1` (chất lượng đầu ra thô của Claude ở `W2`) khỏi `M2` (lỗi người soạn để sót, do người kiểm chéo bắt được ở bước bàn giao `W2 → W3` hoặc phát hiện sau khi gộp).

## 3. Can thiệp chính

Theo TO-BE ở [dashboard mục 4](dashboard-v2.md#4-workflow-trước--sau--owner-tuấn--t1-t2) và hai dòng can thiệp ở Khối A:
- **Xử lý `A1` (đổi bước kiểm ở `W2`):** Ở `W1`, `TEAM.md` thêm cột **Người kiểm** (khác người soạn). Ở `W2`, Claude phải ghi tệp nguồn cạnh mỗi số và nhận định (thiếu nguồn ghi `Chưa có nguồn`); người soạn mở nguồn tính lại hết rồi mới đẩy lên nhánh riêng; người kiểm chéo rà 100% số kết luận + 5 số/nhận định ngẫu nhiên (hoặc 100% nếu lab trước có `M2 > 0`). Bàn giao có giờ chốt (gửi 20:00, kiểm xong trong 60 phút, gộp 22:30, trễ tối đa 30 phút) và đường lui rõ ràng khi AI thiếu căn cứ hoặc trả sai.
- **Xử lý `A2` (đổi mẫu log AI ở `W2`):** Bổ sung 4 cột (`nguồn`, `lỗi phát hiện`, `người kiểm`, `số phút kiểm`), ghi ngay khi kiểm xong một mục để đo được `M1` của cả 3 người và `M2` (chuyển từ `Chưa đo` sang có số). Owner, dấu hiệu hoàn thành và lộ trình 30–60–90 ngày theo dashboard mục 3, 4 và 6.

## 4. Quyết định và căn cứ

Áp dụng luật ở dashboard mục 7, theo thứ tự Dừng → Sửa → Tiếp tục:
- **Không vào Dừng:** chưa ghi nhận sự cố lỗi AI lọt vào bản đã nộp, dữ liệu bịa trình bày như thật, hay lộ dữ liệu cá nhân.
- **Vào Sửa:** `M1` = 9/12 = 75,0% thấp hơn ngưỡng 90%; mẫu mới có 12 mục của 1 người, chưa đủ 20 mục từ cả 3 người; `M2` = `Chưa đo`.
- **Chưa đủ điều kiện Tiếp tục:** cần `M1` ≥ 90% trên ≥ 20 mục của cả nhóm và `M2` = 0 ở 2 lab nhóm liên tiếp.

Nếu các chỉ số trái chiều, `M2` (lỗi người soạn để sót) được ưu tiên hơn `M1` và hơn tốc độ làm bài. Lỗi nào lọt vào bản đã nộp LMS thì không chỉ cộng vào `M2` mà chuyển thẳng sang **Dừng**. **Giới hạn:** log do người dùng tự ghi, có thể ghi thiếu lỗi nhỏ, nên `M1` hiện tại có thể đang cao hơn thực tế.

## 5. Việc tiếp theo

| Việc | Người thực hiện | Hạn | Cách kiểm lại | Điều kiện đổi quyết định |
|---|---|---|---|---|
| Đếm lại độc lập `M1` trên 12 mục Day23–24 và 17 mục Day19 theo đúng đơn vị và quy tắc ở dashboard mục 1 | Nguyên | 13/12/2026 | So với số Huy đếm; lệch mục nào thì hai người cùng xem lại mục đó | Nếu đếm lại ra `M1` ≥ 90% thì vẫn giữ Sửa cho đến khi có `M2` |
| Đưa mẫu log AI 4 cột (nguồn, lỗi phát hiện, người kiểm, số phút kiểm) vào dùng từ lab kế tiếp | Tuấn | 14/12/2026 (trước lab kế tiếp) | Lab kế tiếp có 100% mục dùng Claude điền đủ 4 cột, của cả 3 người | Nếu có người bỏ trống cột ở lab bận thì rút gọn mẫu log ở mốc 30 ngày (dashboard mục 6) |
| Phân công người kiểm chéo cho mỗi phần trong `TEAM.md` của lab kế tiếp; ghi `M2` sau bước kiểm chéo và cập nhật lại sau khi nộp | Huy | 14/12/2026 | `TEAM.md` có cột người kiểm; log có số lỗi người kiểm chéo tìm thấy cho từng phần | `M2` > 0 thì lab sau kiểm 100% số liệu; lỗi lọt vào bản đã nộp LMS thì chuyển sang Dừng |
| Tổng hợp `M1`, `M2` cả nhóm và chốt lại quyết định | Huy | Mốc 30 ngày (11/01/2027) | Đối chiếu bảng mục 7 | Đạt ngưỡng Tiếp tục thì chuyển sang Tiếp tục; có sự cố thì chuyển sang Dừng |

## Sử dụng AI

Huy dùng Claude Code để đọc lại các `AI_SUPPORT_LOG` trong repo lab của nhóm, gợi ý cách đếm, và soạn nháp phần Phạm vi, mốc quyết định và memo. Huy giữ quyết định đổi sang tình huống thật và chọn đơn vị quan sát. Huy đã mở lại từng dòng log để kiểm 3 mục lỗi ở Day23 và 5 mục bị bác ở Day19. Huy cũng dùng Claude Code rà chéo phần của Tuấn và Nguyên để tìm chỗ lệch giữa các mục; Claude chỉ ra định nghĩa `M2` ở Khối B chưa khớp bước kiểm chéo trên nhánh ở TO-BE và mốc chia sẻ 60/90 ngày chưa khớp lộ trình. Huy quyết định sửa mục 7 và memo theo hướng đó. Khi rà `main`, Tuấn phát hiện log Day21–22 không ghi tên công cụ; Huy xác nhận hai lab này dùng công cụ AI khác nên loại ra, baseline `M1` đổi từ 17/21 sang 9/12. Nguyên dùng trợ lý AI (Antigravity) để đọc đề bài, tổng hợp phần quét 5 vùng, Khối A (`A1`, `A2`) và Khối B (`M1`, `M2`), sau đó tự đối chiếu lại toàn bộ số liệu, đơn vị đo và ngưỡng quyết định với Mục 1, Mục 7 và phần TO-BE của Tuấn. Tuấn dùng Claude Code để soạn nháp phần workflow, can thiệp, kiểm soát và lộ trình, lấy ví dụ từ log lab Day21, Day23 và Day24 của chính mình. Tuấn đề xuất độ trễ 30 phút cho các mốc bàn giao, duyệt phạm vi kiểm chéo và các ví dụ trước khi đẩy lên nhánh.
