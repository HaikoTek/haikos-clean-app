<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/hero-dark-vi.png">
    <source media="(prefers-color-scheme: light)" srcset="docs/images/hero-light-vi.png">
    <img src="docs/images/hero-light-vi.png" width="900" alt="Haikos Clean — Know your disk. Keep what matters. Dữ liệu mẫu, không phải máy thật.">
  </picture>
</p>

# Haikos Clean

**Know your disk. Keep what matters.**

Haikos Clean là ứng dụng macOS giúp bạn nhìn rõ những gì đang chiếm dung lượng ổ đĩa — từ cache ứng dụng, trình duyệt, media từ app chat, file lớn, file trùng lặp, bộ cài cũ đến thư mục build của lập trình viên và model AI chạy cục bộ — rồi chỉ đưa vào Thùng rác đúng những mục bạn chọn.

Tải về miễn phí. Chạy native trên cả Apple silicon lẫn Intel Mac từ **macOS 12 Monterey trở lên**. Phát triển bởi [Công ty TNHH HaikoTek](https://haikotek.com/en).

[Tải trên Mac App Store](https://apps.apple.com/app/haikos-clean/id6823184912) | [Tải bản Direct](https://github.com/HaikoTek/haikos-clean-app/releases/latest) | [Trang web](https://haikosclean.haikotek.com/vi) | [English](README.md)

Repo này chỉ lưu **các bản phát hành và tiếp nhận báo lỗi**; mã nguồn không công khai tại đây.

## Vì sao cần Haikos Clean

Ổ đĩa máy Mac thường đầy lên rất nhanh bởi những thứ ít khi bạn để ý: `node_modules` trong các dự án lâu ngày không đụng tới, Xcode `DerivedData` và Simulator, package cache, dữ liệu Docker, media chat, hay hàng chục GB dữ liệu thừa từ các công cụ AI bị macOS gom chung vào System Data.

Haikos Clean quét trực tiếp trên máy Mac, gom nhóm theo từng nguồn và từng dự án, rồi giải thích rõ từng mục trước khi bạn quyết định:

- mục đó là gì và do ứng dụng hay công cụ nào tạo ra
- đang chiếm bao nhiêu dung lượng
- nếu dọn đi sẽ ảnh hưởng gì và có tự tạo lại được không

Bạn có thể chuyển linh hoạt giữa chế độ **Hằng ngày (Everyday)** cho nhu cầu dọn dẹp phổ thông và **Dev & AI** cho các công cụ lập trình cùng không gian làm việc AI. Mọi thứ chỉ thay đổi sau khi bạn xem lại và xác nhận.

## Tính năng chính

### Tổng quan, Hỏi Haikos, Bản đồ dung lượng & Tạo chỗ trống

- **Tổng quan & Quét trực tiếp**: Xem ngay mức dung lượng an toàn có thể giải phóng, phân tách theo bốn mức độ rõ ràng (**Tự tạo lại**, **Mất phiên**, **File của bạn** và **Không xoá**), kèm tiến độ quét theo từng nguồn cùng nút Tạm dừng/Dừng.
- **Hỏi Haikos (Ask Haikos)**: Hỏi bằng ngôn ngữ tự nhiên (hoặc gõ `@` và `/`) để tìm nhanh cache, media chat, thư mục build nặng hay file lớn — xử lý hoàn toàn trên máy Mac, không dùng AI đám mây.
- **Bản đồ dung lượng (Storage Map)**: Biểu đồ treemap trực quan cho thấy dung lượng phân bổ vào cache, bản sao lưu, media, System Data và dự án, đi kèm các tab Bản đồ dọn được, Toàn ổ đĩa, File lớn, File trùng lặp và Tạo chỗ trống.
- **Tạo chỗ trống (Make Room)**: Nhập mức dung lượng muốn giải phóng; Haikos ưu tiên những mục tự tạo lại an toàn nhất và tự động bỏ qua những gì bạn từng khôi phục.

### Chăm sóc máy Mac hằng ngày

- **Desktop & Downloads**: Rà soát nhanh Desktop và Downloads, lọc file dung lượng lớn, file trùng lặp và các bộ cài `.dmg`, `.pkg` cũ.
- **Ứng dụng & File sót lại**: Gỡ ứng dụng trong `/Applications` và `~/Applications` kèm dữ liệu còn sót lại, Group Containers và LaunchAgents của người dùng; kiểm tra bản cập nhật và quản lý Login Items.
- **Sức khoẻ máy (Mac Health)**: Theo dõi trực tiếp ổ đĩa, RAM, CPU và Thùng rác ngay trong ứng dụng và trên menu bar.
- **Hoàn tác & Khôi phục (Undo & Restore)**: Mọi mục đã dọn đều được chuyển vào Thùng rác kèm lịch sử chi tiết để bạn khôi phục về đúng thư mục cũ chỉ với một cú bấm hoặc `Cmd+Z`. Haikos không bao giờ tự dọn sạch Thùng rác.

### Công cụ lập trình & Không gian làm việc AI

- **Công cụ AI & model cục bộ**: Rà soát cache, worktree đã hoàn tất và lịch sử chat của Cursor, Claude Code, Codex, Windsurf, Gemini CLI, Copilot CLI cùng nhiều công cụ AI khác; liệt kê model cục bộ từ Hugging Face và LM Studio (không bao giờ chọn sẵn) cũng như model Ollama kèm lệnh `ollama rm` để bạn tự sao chép và chạy.
- **Dự án (Projects)**: Dọn các thư mục build có thể tạo lại (`node_modules`, `target`, `.venv`, `.build`, `.next`, `.turbo`, `dist`, `Pods`, `.terraform`) ở các dự án đã lâu không mở, giữ nguyên mã nguồn và bỏ qua dự án đang mở trong editor.
- **Build, Xcode & Android**: Dọn `DerivedData`, SwiftUI Previews, Device Support, archive chưa khoá, iOS Simulators, Gradle cache, Android NDK và AVD.
- **Package cache & Docker**: Dọn cache của npm, pnpm, Yarn, Bun, Cargo, pip, CocoaPods, Flutter và Homebrew; cung cấp sẵn lệnh dọn Docker chính thức (`Docker.raw` không bao giờ bị đưa vào Thùng rác).

## Thiết kế ưu tiên sự an toàn

- **Xem kỹ trước khi dọn.** Từng mục đều hiển thị đường dẫn, dung lượng, mức độ an toàn và cách tự tạo lại. Không có tệp nào bị đụng tới khi bạn chưa xác nhận.
- **Danh sách loại trừ cố định.** Mã nguồn dự án, thư mục `.git`, file `.env`, khoá SSH và GPG, macOS Keychain và thông tin xác thực cloud không bao giờ xuất hiện trong danh sách dọn.
- **Không làm gián đoạn việc đang làm.** Các dự án đang mở trong editor hoặc coding agent sẽ được tự động bỏ qua.
- **Luôn vào Thùng rác trước.** Mọi thao tác dọn đều đi qua Thùng rác kèm biên nhận để bạn khôi phục trong lịch sử Hoàn tác ở cả bản Free lẫn Pro.
- **Bảo vệ (Protect).** Phát hiện API key bị lộ trong tệp cấu hình và lịch sử chat AI cục bộ bằng mã rút gọn (fingerprint), hỗ trợ khoá bằng Touch ID và hướng dẫn chuyển key sang macOS Keychain. Tệp chứa key không bao giờ bị đưa vào danh sách dọn.

## Ảnh chụp màn hình

Toàn bộ ảnh dưới đây sử dụng dữ liệu mẫu.

<p align="center">
  <img src="docs/screenshot-vi.png" width="800" alt="Tổng quan: nhìn rõ dung lượng an toàn có thể giải phóng ngay theo bốn mức độ trước khi dọn. Dữ liệu mẫu.">
</p>

<p align="center">
  <img src="docs/images/clean-review-vi.png" width="800" alt="Hỏi Haikos: hỏi bằng ngôn ngữ tự nhiên để tìm cache, media chat, file lớn hay thư mục build nặng ngay trên Mac. Dữ liệu mẫu.">
</p>

<p align="center">
  <img src="docs/images/projects-vi.png" width="800" alt="Dự án: dọn các thư mục build tự tạo lại được ở dự án đang nghỉ mà vẫn giữ nguyên mã nguồn và dự án đang mở. Dữ liệu mẫu.">
</p>

<p align="center">
  <img src="docs/images/ai-tools-vi.png" width="800" alt="Công cụ AI: quản lý cache, phiên chat đã lưu và model cục bộ từ Hugging Face, LM Studio và Ollama. Dữ liệu mẫu.">
</p>

<p align="center">
  <img src="docs/images/restore-vi.png" width="800" alt="Lịch sử hoàn tác: mọi lần dọn đều chuyển vào Thùng rác kèm biên nhận để khôi phục bằng một cú bấm hoặc Cmd+Z. Dữ liệu mẫu.">
</p>

## Cài đặt

**Yêu cầu hệ thống:** macOS 12 Monterey trở lên. Tải về miễn phí.

### Mac App Store

[Tải trên Mac App Store](https://apps.apple.com/app/haikos-clean/id6823184912)

### Tải bản Direct

Tải tệp `.dmg` universal (hỗ trợ cả Apple silicon và Intel) đã ký Developer ID và qua Apple notarize tại [bản phát hành mới nhất](https://github.com/HaikoTek/haikos-clean-app/releases/latest), mở tệp rồi kéo **Haikos Clean** vào Applications. Để kiểm tra cập nhật sau này, mở menu **Haikos Clean** và chọn **Check for Updates…**.

### Homebrew

```bash
brew install --cask haikotek/tap/haikos-clean
```

Cập nhật bằng lệnh:

```bash
brew upgrade --cask haikos-clean
```

Khi cài qua Homebrew, công cụ dòng lệnh `haikos` cũng được thêm vào `PATH`. Chạy `haikos clean` sẽ chỉ in ra kế hoạch dự kiến mà không xoá tệp nào; thêm `--yes` nếu bạn muốn thực thi. Docker không bao giờ nằm trong kế hoạch dọn của CLI.

## Bản Free và Pro

Cả hai kênh phát hành đều đi kèm tính năng quét máy, dọn vào Thùng rác trước, Hoàn tác & Khôi phục, thư mục bảo vệ, Protect, Bản đồ dung lượng, Sức khoẻ máy trên menu bar và rà soát Desktop & Downloads.

Pro là **bản quyền mua một lần**, không thu phí định kỳ và không tự gia hạn, đi kèm **14 ngày dùng thử Pro** tự kết thúc và không tự trừ tiền. Xem chi tiết mới nhất tại [trang bảng giá](https://haikosclean.haikotek.com/vi/pro).

| | Mac App Store | Bản Direct |
| --- | --- | --- |
| Bản Free | 3 lần quét/tháng, dọn tối đa 5 GB mỗi chu kỳ 30 ngày | 3 lần quét/tháng, dọn tối đa 5 GB mỗi chu kỳ 30 ngày |
| Giá Pro | $19.99 mua một lần (giá Mỹ; Apple quy đổi theo đồng tiền địa phương) | $19 mua một lần |
| Phạm vi bản quyền | Mọi máy Mac cùng Apple Account + Family Sharing (tối đa 5 thành viên) | Tối đa 3 máy Mac, không gia hạn |
| Dùng thử | 14 ngày, một lần cho mỗi Apple Account | 14 ngày, một lần cho mỗi máy |

Bản quyền gắn riêng với từng kênh phát hành: mua trên App Store dùng cho bản Mac App Store; bản quyền Direct dùng cho bản Direct và Homebrew.

## Quyền riêng tư

Toàn bộ quá trình quét và dọn diễn ra cục bộ trên máy Mac. Tệp tin, đường dẫn thư mục và kết quả quét nằm hoàn toàn trên thiết bị của bạn. Ứng dụng không yêu cầu tài khoản, không analytics, không quảng cáo và không theo dõi.

Bản Mac App Store chạy trong App Sandbox của Apple và không yêu cầu quyền Full Disk Access. Bản Direct chỉ kết nối mạng khi bạn chủ động kích hoạt bản quyền hoặc kiểm tra tệp feed tĩnh để báo bản cập nhật mới.

Xem đầy đủ tại [Chính sách quyền riêng tư](https://haikosclean.haikotek.com/vi/privacy).

## Báo lỗi & Hỗ trợ

Khi cần báo lỗi, vui lòng [mở issue mới](https://github.com/HaikoTek/haikos-clean-app/issues/new) kèm phiên bản ứng dụng (mở menu **Haikos Clean**, chọn **About Haikos Clean**), phiên bản macOS, kênh cài đặt (Mac App Store, Direct hoặc Homebrew) và các bước tái hiện lỗi. Không dán API key, nội dung tệp `.env`, mã bản quyền hay toàn bộ lịch sử chat vào issue.

Bạn cũng có thể dùng mục **Gửi góp ý (Send feedback)** ngay trong ứng dụng, truy cập [Trang hỗ trợ](https://haikosclean.haikotek.com/vi/support), hoặc gửi email về [info@haikotek.com](mailto:info@haikotek.com).

## Bản quyền

Haikos Clean là phần mềm độc quyền của **Công ty TNHH HaikoTek** (HaikoTek Company Limited). Repo này chỉ dùng để lưu các bản phát hành và tiếp nhận báo lỗi, không chứa mã nguồn.

Bản Mac App Store áp dụng [Apple Standard EULA](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/). Bản Direct áp dụng [Điều khoản sử dụng](https://haikosclean.haikotek.com/vi/terms) và [Chính sách hoàn tiền](https://haikosclean.haikotek.com/vi/refund).

## Liên kết

- [Trang sản phẩm](https://haikosclean.haikotek.com/vi)
- [Bản phát hành mới nhất](https://github.com/HaikoTek/haikos-clean-app/releases/latest)
- [Hướng dẫn & Blog](https://haikosclean.haikotek.com/vi/blog)
- [Bảng giá](https://haikosclean.haikotek.com/vi/pro)
- [Chính sách quyền riêng tư](https://haikosclean.haikotek.com/vi/privacy)
- [Điều khoản sử dụng](https://haikosclean.haikotek.com/vi/terms)
- [Hỗ trợ](https://haikosclean.haikotek.com/vi/support)
- [Mac App Store](https://apps.apple.com/app/haikos-clean/id6823184912)
- [HaikoTek](https://haikotek.com/en)
- Email: [info@haikotek.com](mailto:info@haikotek.com)
