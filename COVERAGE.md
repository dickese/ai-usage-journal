# Mức độ bao phủ

- Lịch sử nhận diện được từ **24/10/2026 đến 01/12/2026** theo UTC+7. Có **7 tuần lịch**, gồm **6 tuần có nhật ký**.
- Nguồn có **1368 bản ghi thread** và **230 ID trong rollout JSONL**. Có **570 phiên liên quan**, gồm 102 phiên chính, 299 subagent và 169 guardian. Đây là ID duy nhất, khác số hiển thị ở sidebar.
- Đã rà **90 phiên chính có hội thoại**. **12 phiên chính** chỉ có metadata. **9 phiên chính đọc được** không tạo mục riêng vì trùng, là hội thoại nhánh, quản lý workspace hoặc thử công cụ.
- Có dữ liệu trích xuất cho **292/299 subagent**. Đã đọc và dẫn riêng **18**. Đã rà tín hiệu lỗi và kết quả theo 54 nhóm phiên cha; phần còn lại chưa audit từng phản hồi. Guardian được kiểm kê metadata.
- Tuần không thấy phiên chính: **2026-W47**.
- Legacy history có 61 dòng, 23 dòng khớp 10 phiên đã biết. Session index có 595 dòng, 261 ID khớp; không có ID bổ sung từ hai nguồn. Thư mục archived_sessions hiện không có rollout JSONL. Nội dung một số phiên cũ vẫn có ở SQLite.
- Có một hàng khả dụng từ cơ sở dữ liệu Goal liên quan Engo_learn, trạng thái paused. Các prompt dùng từ GOAL là dấu hiệu yêu cầu điều phối, chưa chứng minh trạng thái Goal Mode.

## Repository và worktree đã đối chiếu

| Repository | Commit qua git log --all | Worktree đăng ký | Prunable |
|---|---:|---:|---:|
| engolearn-backend | 565 | 16 | 14 |
| engolearn-frontend | 293 | 4 | 3 |
| engolearn-business-doc | 192 | 1 | 0 |
| screen-shot | 3 | 1 | 0 |

Workspace gốc chứa nhiều repo. Repo nghiệp vụ cục bộ là docs/engolearn-business-doc; lịch sử còn nhắc remote engolearn-business-docs-and-tools. Prototype demo-speaking-with-AI xuất hiện trong hội thoại cũ nhưng checkout hiện không còn. Các workspace ngoài root về Topic Authoring, WebSocket rate limit, Quota Integration và Assessment được truy qua metadata, nội dung và worktree.

## Khoảng trống

- Không tìm thấy mẫu MauNhatKyAI_SinhVien.docx theo tên trong D:/prj. Các cột bảng lấy từ yêu cầu.
- Artifact hoặc commit tồn tại trước ngày lịch sử tìm được chưa đủ để gán tác giả AI. Một số rollout, ảnh nguồn và worktree cũ không còn truy được. Không dùng trạng thái hiện tại để suy ra lịch sử.
- Kho memories_1.sqlite không mở được ở chế độ chỉ đọc đã thử. Không đọc auth hoặc cấu hình riêng tư. Chat thông thường của ChatGPT chỉ dùng khi đã được dẫn trong phiên Codex.
- Do còn phiên thiếu dữ liệu và phiên con chưa audit riêng, báo cáo chưa xác nhận bao phủ mọi trường hợp sử dụng AI kể từ đầu dự án.

[Danh mục phiên](evidence/SESSION-INDEX.md) • [Manifest](_audit/manifest.json)
