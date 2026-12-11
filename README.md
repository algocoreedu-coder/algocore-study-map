# AlgoCore Study Map

[Mở Study Map](https://algocoreedu-coder.github.io/algocore-study-map/)

## Thêm buổi học

1. Sao chép [mẫu buổi ôn tập](templates/mau-buoi-on-tap.md) vào `content/`, đặt tên như `001-ten-bai.md` rồi thay các phần trong ngoặc vuông. Mỗi số buổi dùng một lần. Dùng chữ thường không dấu và dấu gạch nối trong tên file.
2. Viết một tiêu đề `#` cho tên buổi. Đoạn văn đầu là phần Nhớ nhanh. Dùng `##` cho nhánh chính và `###` cho nhánh con. Dùng `>` cho đáp án mở sau khi học viên tự trả lời. [Xem một bài mẫu](templates/mau-vong-lap-for.md).
3. Commit rồi push lên `main`. [GitHub Actions](https://github.com/algocoreedu-coder/algocore-study-map/actions) tự build lại Study Map và cập nhật GitHub Pages.
4. Gửi học viên link của buổi, ví dụ [Buổi 01](https://algocoreedu-coder.github.io/algocore-study-map/bai/001/). Link dựa trên số buổi. Đổi tiêu đề hoặc tên file và giữ nguyên số để giữ link cũ.

Trang đầu mở buổi có số lớn nhất. Danh sách buổi học sắp xếp theo số. Website và repo đều công khai, phù hợp với tài liệu được phép chia sẻ.

Đặt hình trong `media/` và chèn một dòng riêng dưới chủ đề, dạng `![Mô tả ảnh](../media/unit-01/ten-hinh.png "Chú thích")`. GIF dùng cùng cú pháp. Đặt thêm hình tĩnh `ten-hinh-still.png` cạnh `ten-hinh.gif` để học viên chủ động phát hoặc dừng chuyển động.

## Xem tại máy

Dùng Node.js 22 trở lên. Chạy `node build.mjs` rồi mở `dist/index.html`. Các trang được tạo trong `dist/`. Khi thêm một buổi, chỉ cần commit file Markdown và tài nguyên nguồn cần thiết cho bài.
