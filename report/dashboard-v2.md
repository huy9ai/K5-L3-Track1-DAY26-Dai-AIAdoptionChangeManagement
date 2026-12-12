# Dashboard Hành Động v2 · Nhóm Dai

> **Tình huống:** Trợ lý AI đặt vé Zalo cho Nhà xe Đồng Hành.
> Mỗi người chỉ sửa mục có tên mình để tránh xung đột. Xóa các dòng hướng dẫn `>` và `[...]` trước khi nộp.
> Số chưa đo ghi `Chưa đo` + người đo + cách lấy mẫu + ngày dự kiến. Không điền số giả.

---

## 1. Phạm vi · *Owner: Huy* · P1, P2

| Mục | Nội dung |
|---|---|
| Công cụ AI và chức năng liên quan | [...] |
| Nhóm người dùng chính | [...] |
| Người quyết định / chịu trách nhiệm dữ liệu / nhận ca chuyển cấp | [...] |
| Mục tiêu công việc (đầu ra dùng vào việc gì, ai nhận, thế nào là xong) | [...] |
| Triệu chứng quan sát được (ai, bước nào, dấu hiệu gì, phạm vi, kỳ quan sát) | [...] |
| Đơn vị quan sát (một ca là gì) | [...] |
| Quy tắc đưa vào / loại ra | [...] |

### 1.1 Workflow trong phạm vi · *Owner: Tuấn* · P1

| Mã | Tên workflow | Điểm bắt đầu | Đầu vào | Các bước chính hiện tại (AI ở đâu) | Đầu ra và điểm kết thúc | Ngoài phạm vi |
|---|---|---|---|---|---|---|
| W1 | [...] | | | | | |
| W2 | [...] | | | | | |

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
| A1 | | | | | | |
| A2 | | | | | | |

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
| M1 | Sản phẩm | | | | | | | |
| M2 | Workflow | | | | | | | |

---

## 6. Lộ trình 30–60–90 ngày · *Owner: Tuấn* · T3

| Chặng | Việc phải xong | Người phụ trách | Dữ liệu cần xem (M#) | Điều kiện qua mốc | Nếu không qua |
|---|---|---|---|---|---|
| 0–30 ngày | | | | | |
| 31–60 ngày | | | | | |
| 61–90 ngày | | | | | |

---

## 7. Mốc quyết định Tiếp tục / Sửa / Dừng · *Owner: Huy* · D3

> Thứ tự ưu tiên: rủi ro buộc Dừng → dưới mục tiêu/chưa đủ bằng chứng thì Sửa → đủ điều kiện mới Tiếp tục (tiếp tục pilot ≠ mở rộng).

| Quyết định | Chỉ số / sự cố kích hoạt | Kỳ đo / thời điểm | Hành động | Người thực hiện | Mốc kiểm tra lại |
|---|---|---|---|---|---|
| Dừng | | | | | |
| Sửa | | | | | |
| Tiếp tục | | | | | |

**Khi chỉ số trái chiều:** [ngưỡng chất lượng/rủi ro nào được ưu tiên hơn tốc độ hay lượt dùng]
