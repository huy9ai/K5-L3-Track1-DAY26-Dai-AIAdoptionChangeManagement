# TEAM — Danh sách thành viên nhóm

- **Tên nhóm:** Dai
- **Nhóm trưởng:** Bùi Gia Huy (GitHub `huy9ai`)
- **Tình huống làm bài:** nhóm Dai dùng trợ lý AI Claude để làm bài lab K5 (tình huống thật, bằng chứng từ log AI trong các repo lab của nhóm)
- **Repo nộp bài:** https://github.com/huy9ai/K5-L3-Track1-DAY26-Dai-AIAdoptionChangeManagement

## Thành viên

| STT | Họ và tên | MSSV | Vai trò | Phân công |
|---:|---|---|---|---|
| 1 | Bùi Gia Huy | 2A202603525 | Nhóm trưởng · Điều phối + Đo lường & quyết định | Phần Phạm vi của dashboard; mốc quyết định Tiếp tục/Sửa/Dừng; toàn bộ `report/decision-memo.md`; `TEAM.md`, link README và nộp bài |
| 2 | Đinh Trần Nguyên | 2A202603517 | Bằng chứng & QA | Quét năm vùng; Khối A (nguyên nhân A1/A2, bằng chứng, framework); các trường đo của Khối B (công thức, baseline/kế hoạch đo, target, dữ liệu, owner, hành động); rà số liệu và bảo mật |
| 3 | Bùi Đức Tuấn | 2A202603902 | Workflow | Bảng workflow W1–W3; AS-IS/TO-BE; phân công người–AI; kiểm soát, bàn giao, đường lui; lộ trình 30–60–90; nối A# → M# |

Chi tiết lịch theo phút: [PHAN-CONG.md](PHAN-CONG.md).

## INDIVIDUAL — Đóng góp của từng thành viên

Mỗi người tự cập nhật mục của mình sau khi làm: ghi việc thực tế đã làm, không chỉ chép lại phân công ban đầu.

### BuiGiaHuy-2A202603525

- **Công việc đã làm:** Fork và setup repo, chia việc cho 3 người. Đổi tình huống từ dự án giả lập (Trợ lý đặt vé Zalo) sang tình huống thật là cách nhóm dùng Claude khi làm lab, để có bằng chứng quan sát được. Viết phần Phạm vi: công cụ, nhóm người dùng, triệu chứng, đơn vị quan sát, quy tắc đưa vào/loại ra. Đếm log Day21–24 và 17 mục Day19; sau phản biện của Tuấn, loại Day21–22 vì dùng công cụ AI khác, còn 12 mục Day23–24. Viết luật Tiếp tục/Sửa/Dừng và memo quyết định. Rà chéo phần của Tuấn và Nguyên; thống nhất lại định nghĩa `M2` và mốc chia sẻ 90 ngày giữa mục 7, Khối B, lộ trình và memo.
- **Minh chứng:** `report/dashboard-v2.md` mục 1 và mục 7; `report/decision-memo.md`; `PHAN-CONG.md`; commit `b50668e`, `0565a28` và commit hoàn thiện phần nhóm trưởng.
- **Điều đã học:** Dùng AI nhiều chưa có nghĩa là đã adoption: Claude được dùng ở 12/12 mục việc Day23–24 nhưng không ai chịu trách nhiệm kiểm đầu ra, nên thước đo phải là lỗi bị để sót chứ không phải lượt dùng. Một chỉ số chỉ dùng được khi định nghĩa của nó khớp đúng với bước trong workflow nơi nó được đo. Lần này `M2` từng bị lệch giữa Khối B và TO-BE, và nếu không rà chéo thì người chấm đối chiếu sẽ thấy ngay.

### DinhTranNguyen-2A202603517

- **Công việc đã làm:** Quét 5 vùng chẩn đoán (đánh dấu rõ vùng có tín hiệu và vùng chưa đủ dữ liệu); hoàn thiện Khối A với 2 nguyên nhân gốc `A1` (Tin cậy) và `A2` (Đo lường) kèm bằng chứng, hạn chế dữ liệu và 2 framework (Chuỗi kiểm soát tin cậy, Chỉ số và mốc quyết định) cùng tác động thiết kế; hoàn thiện Khối B (`M1` cấp sản phẩm, `M2` cấp workflow) khớp công thức, ngưỡng và hành động ở Mục 7.
- **Minh chứng:** `report/dashboard-v2.md` mục 2, mục 3 (cột chẩn đoán, bằng chứng, framework của `A1`, `A2`) và mục 5 (`M1`, `M2`).
- **Điều đã học:** Phân biệt rõ mức độ sử dụng AI với chất lượng đầu ra và hiệu quả kiểm soát của workflow; luôn ghi rõ `Chưa đo` kèm kế hoạch đo và hạn chế dữ liệu thay vì suy đoán.

### BuiDucTuan-2A202603902

- **Công việc đã làm:** Viết bảng workflow `W1`–`W3`. Dựng AS-IS/TO-BE cho `W2`: phân công người–AI, giờ bàn giao, đường lui và ba ca đi qua luồng mới. Viết bảng kiểm soát ở ba thời điểm, cột can thiệp cho `A1`, `A2` và nối sang `M1`, `M2`. Lập lộ trình 30–60–90 ngày. Đề xuất cho mỗi mốc bàn giao có độ trễ 30 phút.
- **Minh chứng:** `report/dashboard-v2.md` mục 1.1, mục 3 (hai cột can thiệp và chỉ số liên kết), mục 4 và mục 6; commit `273e0cc`.
- **Điều đã học:** Ghi "có người kiểm" là chưa đủ nếu chỉ chạy một lượt. Phải có thêm tên người nhận, giờ gửi, hạn trả lời và cách xử lý khi trễ thì luồng mới chạy được. Vì vậy tôi thêm độ trễ 30 phút: mốc quá cứng thì nhóm khó theo, chưa kể còn gặp vấn đề kỹ thuật mà người làm không kiểm soát được.
