CEO Garry Tan - President & CEO of Y Combinator chia sẻ "VĂN PHÒNG SỐ AGENTIC AI " - Gstack là một bộ skill/workflow cho Claude Code và các agent hỗ trợ chuẩn SKILL.md.
Quy trình vận hành của gstack
Repo này được thiết kế như một sprint engine, đi theo chuỗi:
Think → Plan → Build → Review → Test → Ship → Reflect.
Điểm hay là mỗi skill không đứng riêng lẻ. Output của bước trước sẽ trở thành input cho bước sau: /office-hours tạo design doc, /plan-ceo-review và /plan-eng-review đọc lại để phản biện, /review kiểm tra code, /qa dùng browser thật để test flow, rồi /ship chốt phát hành. Chính liên kết giữa các bước mới là phần “xương sống” của hệ thống.
Các skill nổi bật trong gstack
Một số lệnh quan trọng nhất gồm:
/office-hours để tái định nghĩa vấn đề sản phẩm;
/plan-ceo-review để xem lại scope và tìm “10-star product”;
/plan-eng-review để khóa kiến trúc, luồng dữ liệu, edge cases, test plan;
/plan-design-review và /design-consultation để giảm “AI slop” trong thiết kế;
/review để phát hiện lỗi production mà CI có thể bỏ sót;
/investigate để debug có hệ thống;
/qa để mở trình duyệt thật, test, sửa lỗi, rồi sinh regression test;
/ship để chuẩn bị release;
ngoài ra còn có các skill như /document-release, /guard, /freeze, /browse, /connect-chrome, /codex, /retro…
Bảo mật, kiểm soát và telemetry
Repo có các cơ chế giảm rủi ro như /freeze, /guard, /unfreeze để giới hạn phạm vi chỉnh sửa file khi làm việc nhạy cảm. Về telemetry, gstack ghi rõ là mặc định tắt, chỉ bật khi người dùng đồng ý; dữ liệu gửi đi chỉ gồm loại skill, thời lượng, trạng thái thành công/thất bại, version, hệ điều hành — không gửi code, prompt, repo name hay nội dung người dùng.