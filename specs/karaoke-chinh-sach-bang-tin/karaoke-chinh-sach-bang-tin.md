# Chính sách: thêm bài viết và ảnh trên bảng tin (dev/karaoke-chinh-sach-bang-tin)

Đối chiếu với mã app khi khai App Privacy thì thấy chính sách thiếu một mục và có một câu chưa đúng:

- Mục 3 chưa ghi bài viết và ảnh khách đăng lên bảng tin Sàn hát (`san.js`, `/fnew`). Đã thêm.
- Câu "ảnh, video chỉ truyền thẳng tới loa, không qua máy chủ" chỉ đúng với ảnh, video gửi lên loa; ảnh đại diện và ảnh bảng tin có lên máy chủ. Đã sửa lại phạm vi câu.
- Đủ 6 ngôn ngữ, chỉ đổi chữ.

Từ lần soát lại, đối chiếu thêm với mã:
- Bảng tin tự xoá sau 90 ngày (trừ bài ghim), bài hát dưới 5 lượt nghe có thể tự xoá sau 180 ngày (`san.js`, `alarm`).
- Phòng hát trực tiếp truyền giọng hát qua nhà cung cấp đám mây (`room.js`): thêm một hàng ở mục 3 và ghi ở mục 6.
- Thông báo nội bộ qua Telegram có tên, email khi tạo tài khoản, mã loa, tên bài hát, đoạn đầu bài đăng (`tgNotify`): ghi ở mục 6.
- Mục 10: quyền ảnh có thêm đăng bảng tin.
