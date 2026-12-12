# Phân công nhóm Dai · Day26 · AI Adoption & Change Management

> Tệp làm việc nội bộ. Có thể xóa trước khi nộp; phân công chính thức ghi vào `TEAM.md`.

## Tình huống

**Đã đổi:** nhóm Dai dùng trợ lý AI **Claude** để làm bài lab K5. Lý do đổi: dự án Trợ lý đặt vé Zalo dùng dữ liệu giả lập, chưa có người dùng thật, trong khi đề yêu cầu một tình huống thật quan sát được. Bằng chứng nằm ngay trong các repo lab của nhóm: `AI_SUPPORT_LOG` của Day19 (lab nhóm) và Day21–24 (lab cá nhân của Huy), lịch sử commit. Huy đã viết xong Phạm vi (mục 1), luật quyết định (mục 7) và nháp memo; Nguyên và Tuấn đọc mục 1 trước khi bắt đầu.

## Nguyên tắc chia

- 3 người, 4 vai của đề (Điều phối · Workflow · Bằng chứng & QA · Đo lường & quyết định) → nhóm trưởng kiêm Điều phối + Quyết định.
- Chia theo **phần của dashboard và tiêu chí rubric**, để mỗi người chịu trách nhiệm một khối điểm rõ ràng (~30–37/100 điểm mỗi người).
- Mọi người cùng làm 12 phút đầu (khóa phạm vi) và cùng phản biện ở 20 phút cuối. Ai cũng phải giải thích được chuỗi: triệu chứng → bằng chứng → nguyên nhân → can thiệp → chỉ số → quyết định.

## Bảng phân công

| Thành viên | Vai | Phần phụ trách trong bài | Tiêu chí rubric | Điểm |
|---|---|---|---|---:|
| **TV1 · Bùi Gia Huy (nhóm trưởng)** | Điều phối + Đo lường & quyết định | Phần **Phạm vi** của `report/dashboard-v2.md` (công cụ, nhóm người dùng, mục tiêu, triệu chứng, đơn vị quan sát, quy tắc đưa vào/loại ra) · **Mốc quyết định Tiếp tục/Sửa/Dừng** · Toàn bộ `report/decision-memo.md` · `TEAM.md`, link trong `README.md`, nộp LMS | P1, P2, D3, M1, M2 | 33 |
| **TV2 · Đinh Trần Nguyên** | Bằng chứng & QA | **Quét năm vùng** · **Khối A**: 1–2 nguyên nhân gốc `A1/A2` kèm bằng chứng, chọn framework và giải thích nó đổi thiết kế gì · **Khối B**: công thức, đơn vị, baseline/kế hoạch đo, target, dữ liệu đo, owner, hành động khi xấu cho từng `M#` · Rà số liệu & bảo mật toàn bài | C1, C2, C3, D2 | 37 |
| **TV3 · Bùi Đức Tuấn** | Workflow | Bảng **2–4 workflow `W#`** trong Phạm vi · **AS-IS / TO-BE** · Phân công người–AI (Mollick: Just Me / Delegated / Automated) · **Kiểm soát 3 thời điểm** + bàn giao + đường lui · **Lộ trình 30–60–90** · Nối mỗi `A#` sang ≥1 `M#` (đủ cấp sản phẩm + cấp workflow) | T1, T2, T3, D1 | 30 |

## Lịch 120 phút theo người

| Phút | Huy · Nhóm trưởng | Nguyên · Bằng chứng & QA | Tuấn · Workflow |
|---|---|---|---|
| 0–12 | **Chủ trì** chốt công cụ, nhóm người dùng, triệu chứng, đơn vị quan sát; viết phần Phạm vi | Liệt kê bằng chứng sẵn có / được phép dùng (ẩn danh) | Viết bảng `W1…W4` (bắt đầu, đầu vào, bước, đầu ra, ngoài phạm vi) |
| 12–40 | Giữ giờ; gom thông tin hiện trạng pilot Zalo cho Nguyên và Tuấn; checkpoint phút 40 | Quét 5 vùng (Có tín hiệu / Chưa thấy / Chưa đủ dữ liệu); chốt `A1`, `A2` + bằng chứng; chọn framework | Vẽ AS-IS cho từng `W#`, đánh dấu đúng bước bị nghẽn |
| 40–65 | Nháp luật quyết định (thứ tự: rủi ro buộc Dừng → Sửa → Tiếp tục; pilot ≠ mở rộng) | Viết các dòng Khối A (triệu chứng, vùng, `W#`, bằng chứng, nguyên nhân, framework, can thiệp) | TO-BE, phân công người–AI, bàn giao (người nhận, hạn, quá hạn), kiểm soát trước/trong/sau, lộ trình 30–60–90 |
| 65–80 | Dashboard v1: duyệt mỗi chỉ số có dẫn tới hành động không | Khối B v1: ≥1 chỉ số cấp sản phẩm + ≥1 cấp workflow, đủ các trường | Nối `A# → M#`; gắn điều kiện qua mốc 30/60/90 với `M#` |
| 80–100 | Chốt ngưỡng + kỳ đo + quy tắc khi chỉ số trái chiều; bắt đầu memo | Khối B v2: chốt baseline/“Chưa đo” + người đo + ngày đo; không có số giả | Hoàn thiện TO-BE theo 3 ca: ca chuẩn, ca thiếu dữ liệu, ca AI sai nghe hợp lý |
| 100–120 | Hoàn thiện memo (5 ý + ghi chú dùng AI); `TEAM.md`; link README; push & nộp | **Phản biện chéo** phần của Tuấn (A# → M# → memo); rà số, mẫu số, ẩn danh | **Phản biện chéo** phần của Nguyên; kiểm mọi chuyển cấp có người nhận + đường lui |

## Cách làm trên repo để tránh xung đột

- Fork: https://github.com/huy9ai/K5-L3-Track1-DAY26-Dai-AIAdoptionChangeManagement (các thành viên đã được mời làm collaborator).
- Mỗi người chỉ sửa **mục có tên mình** trong `report/dashboard-v2.md` (khung đã tạo sẵn, mỗi mục ghi owner).
- `git pull` trước khi sửa, commit nhỏ, push sớm. Hoặc làm nhánh riêng `tv2/chan-doan`, `tv3/workflow` rồi nhóm trưởng merge vào `main`.
- Bản được chấm là commit mới nhất trên `main` trước 23:59 (UTC+7).

## Checklist nhóm trưởng trước khi nộp

- [ ] `TEAM.md` ở thư mục gốc: tên nhóm **Dai**, nhóm trưởng, đủ 3 người (họ tên, MSSV, vai trò, phân công) + mục INDIVIDUAL của từng người, không còn dòng mẫu.
- [ ] `report/dashboard-v2.md` và `report/decision-memo.md` có link trong `README.md`.
- [ ] Memo khớp dashboard: cùng phạm vi, mã `A#`/`M#`, ngưỡng, quyết định.
- [ ] Không có dữ liệu định danh / số giả; số chưa đo ghi rõ “Chưa đo” + kế hoạch đo.
- [ ] Đối chiếu [RUBRIC.md](RUBRIC.md) và checklist.
- [ ] Nộp **một** link fork lên LMS mục Day26.
