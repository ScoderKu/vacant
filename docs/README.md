# VACANT Documentation Index

**Tài liệu tham chiếu thiết kế và sản xuất — Baseline v1.0**  
**Cập nhật:** 2026-12-10  
**Trạng thái dự án:** Design / Pre-production

## Cách đọc tài liệu

1. Đọc `00_PROJECT_CHARTER.md` để hiểu mục tiêu và nguyên tắc không được đánh mất.
2. Đọc `01_GAME_DESIGN.md` và `02_GAMEPLAY_AND_UX.md` để nắm trải nghiệm game.
3. Đọc `03_EVENT_AND_LEVEL_PROGRESSION.md` và `04_SAVE_PROFILE_TIMELINE.md` để hiểu tiến trình và lưu game.
4. Đọc `05_TECHNICAL_DIRECTION.md`, `06_PERFORMANCE_AND_COMPATIBILITY.md` và `07_PRODUCTION_PLAN.md` trước khi bắt đầu xây dựng prototype.
5. Dùng `08_OPEN_DECISIONS.md` làm danh sách công việc thiết kế còn lại.

## Quy ước trạng thái

- **APPROVED BASELINE** — Người dùng đã duyệt; dùng làm phương án hiện tại, vẫn có thể điều chỉnh khi có lý do.
- **PROPOSED** — Đề xuất kỹ thuật/thiết kế, chưa được duyệt cuối cùng.
- **OPEN** — Chưa có quyết định; không tự suy diễn thành yêu cầu.
- **VALIDATED** — Đã được kiểm chứng bằng prototype, playtest hoặc đo hiệu năng. Hiện chưa có mục tiêu kỹ thuật nào được xác nhận là VALIDATED chỉ từ tài liệu này.
- **DEFERRED** — Cố ý để lại cho giai đoạn sau.

## Phạm vi và nguồn sự thật

- Các tài liệu này tổng hợp những gì đã trao đổi và được duyệt đến ngày cập nhật.
- Khi có thay đổi, cập nhật tài liệu liên quan và ghi lý do trong `CHANGELOG.md`.
- Nếu hai tài liệu mâu thuẫn, ưu tiên quyết định mới nhất được người dùng xác nhận; sau đó cập nhật cả hai tài liệu để loại bỏ mâu thuẫn.
- Behavioral Loop và Puzzle Rules vẫn **OPEN** ở mức thiết kế chi tiết. Các tài liệu chỉ ghi nhận định hướng và ràng buộc đã thống nhất.

## Cây tài liệu

```text
README.md
 docs/
 ├── README.md
 ├── 00_PROJECT_CHARTER.md
 ├── 01_GAME_DESIGN.md
 ├── 02_GAMEPLAY_AND_UX.md
 ├── 03_EVENT_AND_LEVEL_PROGRESSION.md
 ├── 04_SAVE_PROFILE_TIMELINE.md
 ├── 05_TECHNICAL_DIRECTION.md
 ├── 06_PERFORMANCE_AND_COMPATIBILITY.md
 ├── 07_PRODUCTION_PLAN.md
 ├── 08_OPEN_DECISIONS.md
 ├── CHANGELOG.md
 └── templates/
     ├── LEVEL_DESIGN_TEMPLATE.md
     ├── EVENT_SPEC_TEMPLATE.md
     └── FEATURE_SPEC_TEMPLATE.md
```
