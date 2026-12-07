---
name: ai-video-master-generator
description: Quy trình toàn diện để tạo và tự động hóa sản xuất video AI từ văn bản (text-to-video) và hình ảnh (image-to-video) trực tiếp trên điện thoại di động hoặc thông qua API Python trên GitHub. Use when building automated video workflows, writing motion prompts, or generating AI videos for TikTok, Reels, and YouTube.
---

# AI Video Master Generator

Tài liệu chuẩn hóa quy trình thiết kế, viết câu lệnh (prompt) và tự động hóa việc sản xuất video bằng trí tuệ nhân tạo từ văn bản và hình ảnh gốc. Quy trình được tối ưu hóa để thao tác trực tiếp trên thiết bị di động kết hợp cùng hạ tầng đám mây (GitHub / API).

## 1. Công Cụ & Môi Trường Triển Khai

Tùy thuộc vào nhu cầu sản xuất nhanh hay tự động hóa hàng loạt, lựa chọn một trong hai phương thức sau:

* **Thao tác trực tiếp trên trình duyệt & ứng dụng di động (Không cần code):**
  * **Tạo hoạt cảnh/chuyển động từ văn bản & ảnh:** Kling AI, Luma Dream Machine, Pixverse (truy cập qua trình duyệt Chrome/Safari trên điện thoại).
  * **Dựng video tự động từ kịch bản & lồng tiếng:** CapCut Mobile (tính năng *Script to Video*), InVideo AI, Canva.
* **Tự động hóa qua API & Mã nguồn (Chạy trên GitHub Codespaces / Cloud):**
  * Kết hợp **Gemini API** (tự động viết kịch bản, dịch và tối ưu prompt chuyển động) với các **Video Generation API** (như Fal.ai, Replicate) thông qua Python.

---

## 2. Quy Trình 3 Bước Sản Xuất Video Chuẩn

### Bước 1: Chuẩn bị Kịch bản & Câu lệnh (Prompt Engineering)
Chia nội dung video ngắn (TikTok/Reels/Shorts) thành 3 phần rõ ràng: **Hook (0-3s)** -> **Nội dung chính (3-12s)** -> **Kêu gọi hành động CTA (12-20s)**.

* **Cấu trúc Prompt cho Text-to-Video (Văn bản thành video):**
  `[Chủ thể & Hành động] + [Bối cảnh & Ánh sáng] + [Góc máy & Chuyển động camera] + [Chất lượng hình ảnh]`
  * *Ví dụ:* `A young man wearing a clean black basic t-shirt adjusting his collar in front of a mirror, soft studio lighting, slow zoom-in camera movement, 4k photorealistic.`
* **Cấu trúc Prompt cho Image-to-Video (Ảnh thành video):**
  Giữ nguyên mô tả đối tượng từ ảnh gốc, chỉ tập trung mô tả **chuyển động** mong muốn để tránh làm biến dạng chi tiết sản phẩm/khuôn mặt.
  * *Ví dụ:* `Smooth camera pan around the subject, subtle fabric movement in gentle breeze, natural sunlight reflections, cinematic slow motion.`

### Bước 2: Thiết lập Thông số & Gọi Xử lý AI
* **Tỷ lệ khung hình (Aspect Ratio):**
  * Chọn `9:16` cho video dọc (TikTok, Facebook Reels, YouTube Shorts).
  * Chọn `16:9` cho video ngang (YouTube thông thường, website).
* **Xử lý bất đồng bộ (Khi chạy qua API):**
  * Quá trình render video thường mất từ 30 giây đến 2 phút. Luôn sử dụng cơ chế kiểm tra trạng thái định kỳ (Polling) hoặc Webhook để chờ server hoàn tất trước khi tải file `.mp4`.

### Bước 3: Hậu kỳ & Hoàn thiện trên Điện thoại
* Tải các đoạn video `.mp4` đã xuất về điện thoại.
* Đưa vào **CapCut Mobile** để ghép nối các phân đoạn, thêm phụ đề tự động (*Auto Captions*), chèn nhạc nền bắt tai và gắn giỏ hàng/liên kết trước khi đăng tải.

---

## 3. Cấu Trúc Kho Lưu Trữ GitHub Chuẩn

Để quản lý dự án tự động hóa trên GitHub và chạy trực tiếp trên điện thoại qua GitHub Codespaces, tổ chức thư mục theo cấu trúc sau:

```text
ai-video-automation/
├── SKILL.md                 # File hướng dẫn và định nghĩa quy trình chuẩn này
├── requirements.txt         # Danh sách thư viện Python (google-genai, requests, python-dotenv)
├── .env                     # Lưu trữ API Keys (GEMINI_API_KEY, VIDEO_API_KEY) - Không đẩy lên Git công khai
├── main.py                  # Script xử lý gọi API tạo video từ text/image và tự động tải file MP4
└── outputs/                 # Thư mục lưu trữ các video thành phẩm
