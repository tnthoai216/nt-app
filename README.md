# NT APP – Medical Evidence Center

Bản website độc lập dạng PWA, giao diện tiếng Việt, tối ưu điện thoại.

## Tính năng hiện có
- Thư viện chuyên đề Sản khoa, Siêu âm–Doppler, Phụ khoa, Ung thư phụ khoa, Hiếm muộn, Thủ thuật và Dược lý.
- Tìm kiếm PubMed qua NCBI E-utilities.
- Lưu bài báo vào thư viện cục bộ và xuất JSON dự phòng.
- Trình tạo câu hỏi PICO.
- Liên kết đến ACOG, SMFM, ISUOG, FIGO, RCOG, ESHRE, ASRM, NICE, WHO, CDC, NCCN.
- PWA: có thể thêm vào màn hình chính và cache phần giao diện.

## Chạy thử trên máy tính
Cần chạy qua máy chủ web (không mở trực tiếp file index.html để dùng service worker).
Ví dụ:
```bash
python -m http.server 8000
```
Sau đó mở http://localhost:8000

## Đưa website lên mạng
1. Tạo repository GitHub và tải toàn bộ nội dung thư mục này lên.
2. Bật GitHub Pages trong Settings → Pages → Deploy from a branch → main / root.
3. Mở URL HTTPS được cấp để kiểm tra trên iPhone.
4. Trên iPhone: mở URL bằng Safari → nút Chia sẻ → Thêm vào MH chính.

Có thể dùng Netlify hoặc Cloudflare Pages thay cho GitHub Pages. PWA cần HTTPS để cài đặt và dùng service worker.

## Lưu ý quan trọng
- Đây là bản MVP chạy phía trình duyệt; dữ liệu lưu bằng localStorage trên thiết bị/trình duyệt hiện tại, không tự đồng bộ giữa các máy. Hãy dùng “Xuất dữ liệu” để sao lưu.
- Tra cứu PubMed cần kết nối Internet. Tùy môi trường mạng/trình duyệt, truy vấn NCBI có thể bị giới hạn; bản triển khai quy mô lớn nên dùng backend/proxy và quản lý giới hạn API.
- Chưa có đăng nhập, cơ sở dữ liệu đám mây, đọc PDF toàn văn, AI thẩm định bài báo, hoặc công cụ hỗ trợ quyết định điều trị.
- Không nhập thông tin định danh bệnh nhân hoặc dữ liệu sức khỏe nhạy cảm vào bản này.
- Nội dung phục vụ học tập và tra cứu; cần đối chiếu bài gốc, guideline hiện hành và bối cảnh bệnh nhân. Không thay thế quyết định chuyên môn.
