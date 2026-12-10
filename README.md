# VACANT

**Familiar controls. Unfamiliar experiences.**

VACANT là game khám phá và giải đố kinh dị tâm lý góc nhìn thứ nhất, tập trung vào môi trường có hành vi không như kỳ vọng, những câu chuyện liên kết và cảm giác mắc kẹt trong một thế giới vẫn tuân theo các quy luật vật lý thông thường.

Dự án hiện ở giai đoạn **Design / Pre-production**. Bộ tài liệu này là khung tham chiếu cho thiết kế, tiến độ và quá trình triển khai Godot 4.

> **Trạng thái quyết định:** Approved Baseline có nghĩa là đã được người dùng duyệt và dùng làm phương án hiện tại. Nó không phải cam kết bất biến. Prototype, playtest, kiểm thử hiệu năng và thực tế sản xuất có thể dẫn đến điều chỉnh.

## Tài liệu

Bắt đầu từ [Documentation Index](docs/README.md).

| Tài liệu | Nội dung |
|---|---|
| [Project Charter](docs/00_PROJECT_CHARTER.md) | Tầm nhìn, định vị, nguyên tắc và phạm vi |
| [Game Design](docs/01_GAME_DESIGN.md) | Thể loại, cốt truyện, cấu trúc năm khu vực, art/audio direction |
| [Gameplay & UX](docs/02_GAMEPLAY_AND_UX.md) | Điều khiển, tương tác, HUD, menu, accessibility và completion UI |
| [Event & Level Progression](docs/03_EVENT_AND_LEVEL_PROGRESSION.md) | Main / Mandatory / Extra Events và Main Loop trigger |
| [Save, Profile & Timeline](docs/04_SAVE_PROFILE_TIMELINE.md) | Profile, Campaign, Replay Timeline, Safe Zone, Save Barrier |
| [Technical Direction](docs/05_TECHNICAL_DIRECTION.md) | Godot, kiến trúc đề xuất và cách tổ chức hệ thống |
| [Performance & Compatibility](docs/06_PERFORMANCE_AND_COMPATIBILITY.md) | Mục tiêu iGPU, máy test, renderer và ngân sách tài nguyên |
| [Production Plan](docs/07_PRODUCTION_PLAN.md) | Vertical Slice, roadmap, workflow và kiểm soát scope |
| [Open Decisions](docs/08_OPEN_DECISIONS.md) | Những nội dung chưa chốt, giả định và rủi ro |
| [Templates](docs/templates/) | Mẫu đặc tả level, event và feature |

## Nguyên tắc làm việc

- Không thay đổi quyết định đã duyệt một cách âm thầm. Mọi thay đổi đáng kể cần được ghi vào decision log.
- Behavioral Loop chi tiết và Puzzle Rules vẫn đang chờ người dùng hoàn thiện; tài liệu không tự ý chốt thay.
- Ưu tiên một feature nhỏ, có thể kiểm thử độc lập, trước khi mở rộng.
- Giữ scope phù hợp với solo developer.
- Không hy sinh gameplay hoặc chất lượng nghệ thuật chỉ để hỗ trợ phần cứng quá cũ; ưu tiên PC phổ thông và iGPU tầm trung.

## Trạng thái repo

Bản tài liệu này được chuẩn bị để khởi tạo bộ documentation trong repository. Chưa có mã game hoặc project Godot được xác nhận trong repo tại thời điểm soạn bộ tài liệu.
