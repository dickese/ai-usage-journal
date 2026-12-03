# Phương pháp kiểm toán

1. Mở state_5.sqlite, thread_history_1.sqlite và goals_1.sqlite ở chế độ chỉ đọc. Kiểm kê sessions, archived_sessions, history.jsonl và session_index.jsonl. Nhận diện theo working directory, origin, worktree lịch sử, tên module trong prompt và quan hệ phiên cha–con.
2. Đọc yêu cầu, phản hồi AI, phản biện, bản sửa và kiểm chứng theo trình tự. Dùng timestamp UTC+7 và tuần ISO 8601. Tóm tắt prompt bằng tiếng Việt, giữ ràng buộc và thực thể kỹ thuật. Với tệp đính kèm thiếu, ghi theo phần còn xác minh được.
3. Một mục là một công việc hoặc sự kiện. Gộp prompt lặp, resume/fork và các việc nối tiếp khi có cùng mục tiêu. Một phiên có nhiều mục nếu phát sinh việc độc lập. Loại chào hỏi, retry công cụ, quản lý sidebar và thao tác nhỏ không có tác động kỹ thuật.
4. Dùng git log --all, git worktree list và git show để đọc object lịch sử. Chỉ gắn commit khi hội thoại đã liên kết commit với công việc. File được nêu từ Git hoặc bằng chứng hội thoại. Test là kết quả đã ghi trong lịch sử, không chạy lại trong audit.
5. Tách lỗi AI có bằng chứng khỏi thay đổi yêu cầu, điều chỉnh thiết kế và sự cố nền. Phản hồi của sinh viên và kết quả AI sửa được ghi riêng. Các trường hợp chưa đủ bằng chứng đánh dấu UNVERIFIED. Kết quả tự sửa không tính là việc sinh viên làm.
6. HIGH cần yêu cầu, phản hồi, can thiệp và bằng chứng triển khai hoặc kiểm chứng. MEDIUM dùng khi diễn biến rõ nhưng xác minh chưa đủ. LOW dùng khi chỉ có dữ liệu một phần. Dùng rollout_ordinal của SQLite và số dòng thật của JSONL để truy lại.
7. Không chép thông tin đăng nhập, thông tin cá nhân không liên quan hoặc bản sao log thô vào báo cáo. Truy chứng cứ bằng session ID, timestamp, item ID và vị trí bản ghi.

[Coverage](COVERAGE.md) • [Bằng chứng chi tiết](evidence/ENTRY-EVIDENCE.md) • [Biên bản review](_audit/review-report.md)
