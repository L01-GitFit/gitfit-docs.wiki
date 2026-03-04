# 🚀 ĐỀ XUẤT TÍNH NĂNG & MVP

Dựa trên các Insight từ đối thủ và Market Gap (Khoảng trống thị trường) đã phân tích ở trên, nhóm đề xuất danh sách tính năng cho GitFit như sau:

---

# 🎯 5.1. Chốt tính năng dựa trên Insight & Gap

Từ 4 Gap chính đã xác định, chúng ta chuyển đổi thành các tính năng cụ thể để giải quyết từng vấn đề:

---

## 🧩 Giải quyết Gap 1 (Rào cản UX)

**Tính năng:**
- Giao diện **"Focus Mode"** – Chỉ hiển thị tên bài tập, số Reps/Sets cần làm. Ẩn hoàn toàn các chỉ số RPE/1RM/Macros.
- Thư viện bài tập cơ bản – Hướng dẫn bằng hình ảnh/GIF động thay vì video dài dòng, tải nhanh và dễ hiểu.

---

## 💳 Giải quyết Gap 2 (Rào cản Kinh tế)

**Tính năng:**
- Lịch sử tập luyện trọn đời (Unlimited Log) – Cho phép xem lại toàn bộ quá khứ tập luyện miễn phí (không giới hạn 3 tháng như đối thủ).
- Biểu đồ cân nặng đơn giản – Theo dõi sự thay đổi cân nặng theo tuần/tháng miễn phí.

---

## 🤝 Giải quyết Gap 3 (Thiếu người đồng hành)

**Tính năng:**
- Smart Onboarding (PT Bỏ túi) – Nhập chiều cao, cân nặng, mục tiêu → Hệ thống tự động tính BMI/TDEE và đề xuất lịch tập (giảm mỡ hoặc tăng cơ) phù hợp ngay lập tức.

---

## 🔥 Giải quyết Gap 4 (Động lực duy trì)

**Tính năng:**
- Streak Counter (Chuỗi ngày) – Đếm số ngày tập liên tục, hiển thị ngay màn hình chính để nhắc nhở.
- Daily Summary (Tổng kết ngày) – Màn hình chúc mừng sau khi hoàn thành buổi tập với các thông số tích cực (VD: "Bạn đã nâng tổng cộng 500kg hôm nay!").

---

# 📊 5.2. Ma trận Tác động - Nỗ lực (Impact - Effort Matrix)

Để tối ưu nguồn lực phát triển cho phiên bản đầu tiên, nhóm phân loại các tính năng vào ma trận ưu tiên:

---

## 🟢 TÁC ĐỘNG CAO - NỖ LỰC THẤP  
### (Easy Wins - Cần làm ngay)

1. Tính toán BMI/TDEE tự động (Giải quyết Gap 3 - Logic đơn giản).
2. Bộ đếm Streak & Gamification (Giải quyết Gap 4 - Giữ chân người dùng).
3. Check-list bài tập hàng ngày (Giải quyết Gap 1 - Cốt lõi của app).

---

## 🟡 TÁC ĐỘNG CAO - NỖ LỰC CAO  
### (Strategic Wins - Cân nhắc kỹ)

1. Logic gợi ý lịch tập (Recommendation System) (Giải quyết Gap 3 - Cần thuật toán phân loại).
2. Biểu đồ tiến độ (Visual Charts) (Giải quyết Gap 2 - Cần thư viện vẽ biểu đồ).

---

## 🔵 TÁC ĐỘNG THẤP - NỖ LỰC THẤP  
### (Weak Wins - Có thể làm sau)

1. Chia sẻ mạng xã hội (Social Share).
2. Chế độ tối (Dark Mode).

---

## 🔴 TÁC ĐỘNG THẤP - NỖ LỰC CAO  
### (No Win - Loại bỏ)

1. AI Chatbot tư vấn riêng (Quá phức tạp, dẫm vào vết xe đổ của Freeletics).
2. Tính năng mạng xã hội nội bộ (Newsfeed).

---

# 🧪 5.3. Xác định phạm vi MVP (Minimum Viable Product)

Dựa trên ma trận, nhóm xác định danh sách tính năng cho phiên bản GitFit MVP v1.0 tập trung vào việc:

> 🎯 "Xây dựng thói quen cho người mới"

---

## 📋 Bảng phân loại tính năng MVP

| Nhóm chức năng | MUST HAVE (Phải có trong MVP) | SHOULD / COULD HAVE (Phát triển sau) |
|---------------|--------------------------------|---------------------------------------|
| **🧍 Onboarding (Nhập môn)** | Tính BMI & TDEE: Nhập chỉ số cơ thể → Ra kết quả.<br><br>Gợi ý lộ trình: Tự động gán lịch tập mẫu (VD: Lịch 3 buổi/tuần cho người BMI thấp). | Bảng câu hỏi chi tiết về chấn thương/dụng cụ.<br><br>Đăng nhập bằng Google/Facebook. |
| **🏋️ Workout (Tập luyện)** | Danh sách bài tập hôm nay: Hiển thị bài cần tập.<br><br>Đánh dấu hoàn thành: Cơ chế Check-box đơn giản.<br><br>Hướng dẫn: Hình ảnh tĩnh hoặc GIF. | Đồng hồ bấm giờ (Rest Timer).<br><br>Video hướng dẫn 4K.<br><br>Thay thế bài tập (Swap Exercise). |
| **🔥 Gamification (Động lực)** | Streak Counter: Hiển thị chuỗi ngày tập liên tục.<br><br>Màn hình chúc mừng: Tổng kết ngắn gọn sau buổi tập. | Hệ thống huy hiệu (Badges).<br><br>Bảng xếp hạng (Leaderboard). |
| **📊 Tracking (Theo dõi)** | Lịch sử tập: Danh sách các buổi đã tập (List View). | Biểu đồ trực quan (Charts): Vẽ đồ thị biến thiên cân nặng.<br><br>Export dữ liệu ra Excel/PDF. |
| **⚙️ Hệ thống** | Cơ chế Guest Mode: Dùng thử không cần đăng nhập. | Đồng bộ dữ liệu đám mây (Cloud Sync). |

---
