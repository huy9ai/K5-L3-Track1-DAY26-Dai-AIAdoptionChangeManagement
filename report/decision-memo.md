# Memo quyết định · Nhóm Dai · *Owner: Huy*

> Bản nháp của Huy, viết trước khi Khối A và TO-BE chốt. Các chỗ `[chờ ...]` phải đồng bộ với [dashboard](dashboard-v2.md) ở phút 100–120; xóa các dòng `>` trước khi nộp.

**Gửi:** nhóm Dai (3 học viên K5 · Track 1) · **Ngày:** 12/12/2026 · **Phạm vi:** cách nhóm dùng Claude để soạn nháp sản phẩm lab (W2)

**Quyết định: SỬA.** Đây là **đề xuất có điều kiện**, chưa phải kết luận từ dữ liệu sau can thiệp. Luồng mới chưa chạy, baseline `M1` = 81,0% đang dưới ngưỡng 90%, còn `M2` chưa đo. Nhóm giữ cách dùng Claude, nhưng đổi cách kiểm đầu ra theo luồng TO-BE, rồi đo lại ở mốc 30 ngày.

## 1. Triệu chứng và nguyên nhân

Nhóm đã dùng Claude ở gần như mọi bước làm lab: 21/21 mục việc trong 4 lab cá nhân Day21–24 của Huy, và 17 mục ở lab nhóm Day19. Như vậy vấn đề không nằm ở mức độ sử dụng. Vấn đề nằm ở **W2 · Soạn nháp sản phẩm từ dữ liệu nguồn**: người dùng phải tự kiểm lại bằng tay từng số và từng nhận định Claude đưa ra, và lỗi chỉ lộ ra khi có người tình cờ tự tính lại. Nguyên nhân gốc đang xử lý: `[chờ Nguyên chốt A1, A2 ở Khối A]`. Giả thuyết Huy đưa vào chẩn đoán:
- `A1` · vùng Tin cậy: nhóm không có bước kiểm đầu ra AI chung và không chỉ định ai kiểm phần nào, nên chất lượng phụ thuộc vào việc từng người có tự tính lại hay không.
- `A2` · vùng Đo lường: log AI chỉ ghi "AI làm gì, người làm gì", không ghi lỗi và thời gian kiểm, nên không biết bao nhiêu lỗi đã lọt vào bản nộp.

## 2. Bằng chứng và framework

Bằng chứng đi trước. Ở Day21–24 có **4/21** mục việc chứa lỗi nội dung hoặc số liệu do AI tạo:
- Day21: đáp án sai ở ca `A18`, CSV dư dấu phẩy ở `A15`.
- Day23: ghi nhầm "Có" cho bộ đề, đặt ngưỡng 300.000 đ khiến biên quá thấp, bỏ sót tiền làm lại.

**Cả 4 lỗi đều do người tự tính lại hoặc đọc lại nguồn mà phát hiện**; không script kiểm có sẵn nào của đề bắt được lỗi nào trong số đó. Ở Day19, có 5/17 mục bản đầu bị bác hoặc phải làm lại, và 1 mục AI tự thêm một câu suy luận mà người được phỏng vấn không nói. Các số này do Huy tự đếm trên log của chính nhóm, chưa có người đếm lại và chưa đo thời gian kiểm. Framework: `[chờ Nguyên: tên framework và nó đã làm thay đổi thiết kế ở điểm nào]`.

## 3. Can thiệp chính

`[chờ Tuấn chốt TO-BE ở mục 4 và dòng A# tương ứng]`. Hướng Huy đề xuất: ở W2, mỗi đầu ra Claude có số liệu hoặc nhận định phải ghi kèm tệp nguồn trước khi commit. Một người khác người soạn sẽ kiểm chéo theo mẫu trước khi nộp, và log AI có thêm cột "lỗi phát hiện / người kiểm / nguồn". Owner của từng bước và điều kiện hoàn thành theo dashboard mục 4.

## 4. Quyết định và căn cứ

Áp dụng luật ở dashboard mục 7, theo thứ tự Dừng → Sửa → Tiếp tục:
- **Không vào Dừng:** chưa ghi nhận sự cố lỗi AI lọt vào bản đã nộp, dữ liệu bịa trình bày như thật, hay lộ dữ liệu cá nhân.
- **Vào Sửa:** `M1` = 17/21 = 81,0% thấp hơn ngưỡng 90%; mẫu mới có 21 mục của 1 người, chưa đủ 20 mục từ cả 3 người; `M2` = `Chưa đo`.
- **Chưa đủ điều kiện Tiếp tục:** cần `M1` ≥ 90% trên ≥ 20 mục của cả nhóm và `M2` = 0 ở 2 lab nhóm liên tiếp.

Nếu các chỉ số trái chiều, `M2` (lỗi sót lại trong bản nộp) được ưu tiên hơn `M1` và hơn tốc độ làm bài. **Giới hạn:** log do người dùng tự ghi, có thể ghi thiếu lỗi nhỏ, nên `M1` hiện tại có thể đang cao hơn thực tế.

## 5. Việc tiếp theo

| Việc | Người thực hiện | Hạn | Cách kiểm lại | Điều kiện đổi quyết định |
|---|---|---|---|---|
| Đếm lại độc lập `M1` trên 21 mục Day21–24 và 17 mục Day19 theo đúng đơn vị và quy tắc ở dashboard mục 1 | Nguyên | 13/12/2026 | So với số Huy đếm; lệch mục nào thì hai người cùng xem lại mục đó | Nếu đếm lại ra `M1` ≥ 90% thì vẫn giữ Sửa cho đến khi có `M2` |
| Thêm cột "lỗi phát hiện / người kiểm / nguồn" vào mẫu log AI và áp dụng từ lab kế tiếp | Tuấn | 14/12/2026 (trước lab kế tiếp) | Lab kế tiếp có log đủ 3 cột cho mọi mục dùng Claude | Không có |
| Phân công người kiểm chéo cho mỗi phần trong `TEAM.md` của lab kế tiếp, và ghi `M2` sau khi nộp | Huy | 14/12/2026 | `TEAM.md` có cột người kiểm; dashboard có số `M2` của lab đó | `M2` > 0 thì lab sau kiểm 100% số liệu |
| Tổng hợp `M1`, `M2` cả nhóm và chốt lại quyết định | Huy | Mốc 30 ngày (11/01/2027) | Đối chiếu bảng mục 7 | Đạt ngưỡng Tiếp tục thì chuyển sang Tiếp tục; có sự cố thì chuyển sang Dừng |

## Sử dụng AI

Huy dùng Claude Code để đọc lại các `AI_SUPPORT_LOG` trong repo lab của nhóm, gợi ý cách đếm, và soạn nháp phần Phạm vi, mốc quyết định và memo. Huy giữ quyết định đổi sang tình huống thật và chọn đơn vị quan sát. Huy đã mở lại từng dòng log để kiểm 4 mục lỗi (Day21, Day23) và 5 mục bị bác ở Day19. `[bổ sung phần dùng AI của Nguyên và Tuấn]`
