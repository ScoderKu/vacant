# 00 — VACANT Project Charter

**Status:** APPROVED BASELINE  
**Last updated:** 2026-12-10

## 1. Product statement

VACANT là game first-person psychological horror tập trung vào khám phá, suy luận và những thay đổi đáng ngờ trong một môi trường vật lý quen thuộc.

**Creative principle:** “The world does not break the rules of reality. It simply stops playing by the player's expectations.”

**Positioning line:** “Familiar controls. Unfamiliar experiences.”

Game không cạnh tranh với AAA bằng quy mô hoặc hiệu ứng đồ họa. VACANT hướng đến dấu ấn riêng thông qua gameplay dễ tiếp cận nhưng khác biệt, UX rõ ràng, câu chuyện cuốn hút và bầu không khí nhất quán.

## 2. Project goals

- Tạo trải nghiệm psychological horror grounded, không dựa vào quái vật hoặc chiến đấu.
- Khiến người chơi tò mò, nghi ngờ, cảm thấy bị mắc kẹt và cuối cùng được giải thoát khi tự tìm ra lối đi.
- Dùng các hệ thống gameplay có thể tái sử dụng, đủ sâu nhưng không phức tạp quá mức.
- Hỗ trợ tốt PC phổ thông và iGPU tầm trung mà không hy sinh quá nhiều chất lượng hình ảnh hoặc gameplay.
- Giữ scope thực tế cho một solo developer.

## 3. Product scope

- Góc nhìn: First-person, 3D.
- Thể loại: Psychological horror, exploration, puzzle.
- Engine: Godot 4, GDScript.
- Cấu trúc: 5 khu vực, các câu chuyện địa phương liên kết với bí ẩn lớn hơn.
- Thời lượng mục tiêu: khoảng 3–4 giờ cho một lượt campaign thông thường.
- Desktop-first; mobile là hướng port sau, không phải ràng buộc làm suy giảm bản desktop trong giai đoạn đầu.

## 4. Non-goals

Các mục sau không thuộc định hướng hiện tại:

- Combat-focused gameplay, hệ thống vũ khí hoặc quái vật truy đuổi.
- Health, stamina, death, conventional Game Over hoặc punishment mất tiến trình.
- Supernatural entities, portal, teleportation, impossible geometry, non-Euclidean space hoặc literal reality distortion.
- Open world lớn, crafting, skill tree, economy hoặc inventory nặng.
- Phụ thuộc ray tracing, volumetric fog, SSR, SDFGI, VoxelGI hoặc hiệu ứng GPU cao cấp.
- Online account, server leaderboard hoặc cloud save ở phiên bản đầu.

## 5. Design pillars

### Pillar 1 — Grounded unease

Môi trường vẫn tuân theo vật lý thông thường. Sự bất an đến từ đồ vật, lối đi, ánh sáng, khóa cửa, tài liệu, âm thanh và quy trình vận hành thay đổi trái với kỳ vọng.

### Pillar 2 — Readable, approachable interaction

Điều khiển quen thuộc; một nút tương tác chính; ít HUD; người chơi tập trung vào thế giới thay vì học một bộ điều khiển phức tạp.

### Pillar 3 — Discovery over exposition

Câu chuyện được kể qua môi trường, tài liệu, ảnh, âm thanh và các dấu vết. Không giải thích toàn bộ bí ẩn bằng exposition dài.

### Pillar 4 — Trapped, then released

Trải nghiệm cảm xúc chủ đạo là nhận ra mình bị mắc kẹt, dần tuyệt vọng, rồi cảm nhận sự giải thoát mạnh mẽ khi tự tìm được cách tiếp tục.

### Pillar 5 — Lean production, real quality

Tái sử dụng hệ thống và tài nguyên; không tạo tính năng chỉ vì thú vị về kỹ thuật. Mỗi tính năng phải đóng góp thực sự cho gameplay, UX hoặc câu chuyện.

## 6. Production constraints

- Solo developer.
- Prototype mục tiêu: 10–20 phút, khối lượng ước tính 30–80 giờ (2–4 tuần ở mức 15–20 giờ/tuần).
- Ngân sách lập kế hoạch ban đầu: khoảng 500–1.500 EUR, giải ngân theo giai đoạn.
- Ước tính full-game trước đây: khoảng 900–1.450 giờ; đây chỉ là planning estimate, cần cập nhật sau Vertical Slice.
- Giới hạn scope là yêu cầu cốt lõi, không phải hoạt động tối ưu hóa cuối dự án.

## 7. Decision governance

Approved Baseline không có nghĩa là bất biến. Thay đổi cần:

1. Nêu rõ vấn đề hoặc bằng chứng khiến cần thay đổi.
2. Phân tích ảnh hưởng tới gameplay, narrative, UX, performance, chi phí và save compatibility.
3. Được người dùng duyệt trước khi coi là thay đổi baseline.
4. Cập nhật các tài liệu liên quan và `CHANGELOG.md`.

## 8. Success criteria

VACANT thành công khi:

- Người chơi hiểu cách điều khiển mà không cần tutorial dài.
- Những thay đổi môi trường khiến người chơi muốn điều tra, không chỉ gây khó chịu.
- Puzzle có thể suy luận từ manh mối trong game.
- Main Loop không tạo softlock.
- Low settings vẫn bảo toàn thông tin gameplay quan trọng.
- Game có bầu không khí và câu chuyện đáng nhớ trong phạm vi mà solo developer có thể hoàn thiện.
