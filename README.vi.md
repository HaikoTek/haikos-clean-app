<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/hero-dark-vi.png">
    <source media="(prefers-color-scheme: light)" srcset="docs/images/hero-light-vi.png">
    <img src="docs/images/hero-light-vi.png" width="900" alt="Haikos Clean — Know your disk. Keep what matters. Dữ liệu mẫu, không phải máy thật.">
  </picture>
</p>

# Haikos Clean

**Know your disk. Keep what matters.**

Haikos Clean là ứng dụng macOS giúp bạn nhìn rõ mọi thứ đang chiếm dung lượng ổ cứng—cache ứng dụng và trình duyệt, media từ app chat, file lớn/trùng lặp, bộ cài cũ, thư mục build của lập trình viên và model AI chạy trên máy—và chỉ chuyển vào Thùng rác những mục bạn chủ động chọn.

Tải về miễn phí. Chạy trên Apple silicon và Intel Mac từ **macOS 12 Monterey trở lên**. Phát triển bởi [Công ty TNHH HaikoTek](https://haikotek.com/en).

[Tải trên Mac App Store](https://apps.apple.com/app/haikos-clean/id6823184912) | [Tải trực tiếp (Direct)](https://github.com/HaikoTek/haikos-clean-app/releases/latest) | [Trang web](https://haikosclean.haikotek.com/vi) | [English](README.md)

Kho này chỉ dùng cho **phát hành bản cài và theo dõi issue**; mã nguồn không được công bố tại đây.

## Tính năng chính

Ổ cứng máy Mac đầy rất nhanh và phần lớn không phải dữ liệu bạn làm việc hằng ngày: `node_modules` trong các dự án lâu ngày không mở, Xcode `DerivedData` và Simulator, cache package, dữ liệu Docker, media chat và hàng chục GB dữ liệu thừa từ công cụ AI bị macOS gom chung vào "System Data".

Haikos Clean quét cục bộ ngay trên máy Mac, gom nhóm theo nguồn và dự án, đồng thời giải thích rõ từng mục:

- mục đó là gì và do công cụ nào tạo ra
- đang chiếm bao nhiêu dung lượng
- nếu xoá sẽ mất gì và có tự tạo lại được không

Không có tệp nào bị di chuyển cho tới khi bạn xác nhận.

**Overview, Ask Haikos, Storage Map & Make Room**

- **Overview & Live Scan**: Hiển thị rõ **Safe to free now** và **Found in total** ngay khi mở, kèm tiến độ quét trực tiếp theo từng nguồn và nút Pause/Stop.
- **Ask Haikos**: Hỏi bằng ngôn ngữ tự nhiên (hoặc gõ `@` / `/`) để tìm nhanh cache, media chat, thư mục build cũ hay file lớn—xử lý hoàn toàn cục bộ trên Mac.
- **Storage Map**: Bản đồ treemap trực quan cho thấy dung lượng đi đâu giữa cache, bản sao lưu, media, System Data và các dự án.
- **Make Room**: Chọn mục tiêu dung lượng cần giải phóng; Haikos ưu tiên các mục tự tạo lại an toàn nhất và ghi nhớ những gì bạn đã khôi phục trước đó.

**Chăm sóc máy Mac hằng ngày**

- **Library**: Rà soát Desktop & Downloads, lọc file dung lượng lớn, file trùng lặp và bộ cài `.dmg` / `.pkg` cũ.
- **Apps & Leftovers**: Gỡ ứng dụng kèm các file sót lại, xem bản cập nhật hiện có và quản lý Login Items.
- **Mac Health**: Theo dõi tình trạng ổ đĩa, RAM, CPU và Thùng rác ngay trong app và trên menu bar.
- **Undo & Restore**: Mọi mục xoá đều vào Thùng rác trước, kèm dòng thời gian Undo để khôi phục dễ dàng.

**Công cụ lập trình & Không gian làm việc AI**

- **Công cụ AI & model cục bộ**: Cache, worktree đã xong và lịch sử chat của Cursor, Claude Code, Codex, Windsurf, Gemini CLI, Copilot CLI và các công cụ AI khác; model cục bộ từ Hugging Face và LM Studio (chỉ liệt kê, không tự tích sẵn); model Ollama hiển thị dung lượng kèm lệnh `ollama rm` để bạn chủ động chạy.
- **Projects**: Dọn các thư mục tự tạo lại (`node_modules`, `target`, `.venv`, `.build`, `.next`, `.turbo`, `dist`, `Pods`) ở các dự án lâu ngày không mở, giữ nguyên mã nguồn và các dự án đang mở trong editor.
- **Xcode, iOS & Android**: `DerivedData`, SwiftUI Previews, Device Support, archive không bị khoá, iOS Simulators, Gradle cache, Android NDK và AVD.
- **Cache package & Docker**: npm, pnpm, Yarn, Bun, Cargo, pip, CocoaPods, Flutter và Homebrew; hiển thị lệnh dọn Docker chính thức (`Docker.raw` không bao giờ bị chuyển vào Thùng rác).

## Cách Haikos Clean bảo vệ máy Mac của bạn

- **Xem trước rồi mới dọn.** Mỗi mục đều hiển thị đường dẫn, dung lượng và cơ chế tự tạo lại. Không có gì thay đổi trước khi bạn xác nhận.
- **Không bao giờ đưa vào danh sách dọn:** mã nguồn dự án, thư mục `.git`, file `.env`, khoá SSH và GPG, macOS Keychains và thông tin xác thực cloud.
- **Tôn trọng dự án đang mở.** Các dự án đang mở trong editor hoặc coding agent sẽ được bỏ qua.
- **Vào Thùng rác trước, khôi phục miễn phí.** Mọi lần dọn đều đi qua Thùng rác kèm biên nhận để bạn khôi phục từ Undo history trên mọi gói.
- **Protect.** Phát hiện file API key hoặc key bị lộ trong lịch sử chat AI cục bộ bằng dấu vân tay ngắn (hỗ trợ khoá Touch ID) và hỗ trợ chuyển key vào macOS Keychain. File key không bao giờ bị đưa ra để dọn.

## Ảnh chụp màn hình

Toàn bộ ảnh dưới đây sử dụng dữ liệu mẫu.

<p align="center">
  <img src="docs/screenshot-vi.png" width="800" alt="Overview: nhìn rõ dung lượng an toàn có thể giải phóng ngay và xem trước từng mục trước khi dọn. Dữ liệu mẫu.">
</p>

<p align="center">
  <img src="docs/images/clean-review-vi.png" width="800" alt="Ask Haikos: hỏi bằng ngôn ngữ tự nhiên để tìm cache, dữ liệu chat, file lớn hay thư mục build cũ ngay trên Mac. Dữ liệu mẫu.">
</p>

<p align="center">
  <img src="docs/images/projects-vi.png" width="800" alt="Projects: dọn các thư mục build tự tạo lại được mà vẫn giữ nguyên mã nguồn. Dữ liệu mẫu.">
</p>

<p align="center">
  <img src="docs/images/ai-tools-vi.png" width="800" alt="AI Tools: quản lý lịch sử chat AI, cache và model cục bộ từ Hugging Face, LM Studio và Ollama. Dữ liệu mẫu.">
</p>

<p align="center">
  <img src="docs/images/restore-vi.png" width="800" alt="Undo history: mọi thứ đều vào Thùng rác trước kèm tuỳ chọn khôi phục rõ ràng. Dữ liệu mẫu.">
</p>

## Cài đặt

**Yêu cầu:** macOS 12 Monterey trở lên. Tải về miễn phí.

### Mac App Store

[Tải trên Mac App Store](https://apps.apple.com/app/haikos-clean/id6823184912)

### Tải trực tiếp (Direct download)

Tải file `.dmg` universal (Apple silicon + Intel) đã ký Developer ID và Apple notarize từ [bản phát hành mới nhất](https://github.com/HaikoTek/haikos-clean-app/releases/latest), mở ra và kéo **Haikos Clean** vào Applications. Kiểm tra cập nhật qua **Haikos Clean → Check for Updates…**.

### Homebrew

```bash
brew install --cask haikotek/tap/haikos-clean
```

Cập nhật bằng `brew upgrade --cask haikos-clean`.

Khi cài qua Homebrew, lệnh `haikos` cũng được thêm vào `PATH`. `haikos clean` in ra kế hoạch dọn rồi thoát mà không xoá gì; thêm `--yes` nếu muốn chạy thật. Docker không nằm trong kế hoạch này.

## Bản Free và Pro

Cả hai bản đều có quét máy, dọn vào Thùng rác trước, Undo/Restore, thư mục bảo vệ, Protect, Storage Map, Mac Health trên menu bar và rà soát Desktop & Downloads.

Pro là **mua một lần**, không phải thuê bao và không gia hạn, đi kèm **14 ngày dùng thử Pro** tự kết thúc và không tự trừ tiền. Xem giá mới nhất tại [trang bảng giá](https://haikosclean.haikotek.com/vi/pro).

| | Mac App Store | Tải trực tiếp (Direct) |
| --- | --- | --- |
| Bản Free | 3 lần quét/tháng, dọn tối đa 5 GB mỗi 30 ngày gần nhất | 3 lần quét/tháng, dọn tối đa 5 GB mỗi 30 ngày gần nhất |
| Giá Pro | $19.99 mua một lần (giá Mỹ; Apple hiển thị theo tiền tệ khu vực) | $19 mua một lần |
| Bản quyền | Mọi máy Mac dùng chung Apple Account + Family Sharing (tối đa 5 thành viên) | Tối đa 3 máy Mac, không gia hạn |
| Dùng thử | 14 ngày, một lần cho mỗi Apple Account | 14 ngày, một lần cho mỗi máy |

Giao dịch gắn với từng kênh phát hành: mua trên App Store mở khoá bản Mac App Store; bản quyền Direct mở khoá bản Direct / Homebrew.

## Quyền riêng tư

Mọi thao tác quét và dọn đều chạy cục bộ trên máy Mac. File, đường dẫn và kết quả quét không được tải lên máy chủ. Không cần tài khoản, không analytics, không quảng cáo và không theo dõi.

Bản Mac App Store chạy hoàn toàn trong App Sandbox của Apple và không yêu cầu Full Disk Access. Bản Direct chỉ kiểm tra bản quyền khi bạn chủ động kích hoạt và kiểm tra tệp phiên bản tĩnh để báo cập nhật.

Chi tiết đầy đủ: [Chính sách quyền riêng tư](https://haikosclean.haikotek.com/vi/privacy).

## Báo lỗi & Hỗ trợ

Vui lòng [mở một issue mới](https://github.com/HaikoTek/haikos-clean-app/issues/new) kèm phiên bản app (**Haikos Clean → About Haikos Clean**), phiên bản macOS, kênh cài đặt (Mac App Store, Direct hay Homebrew) và các bước tái hiện lỗi. Không dán API key, nội dung file `.env`, mã bản quyền hay toàn bộ lịch sử chat vào issue.

Bạn cũng có thể dùng **Send feedback** trong app, xem [Trang hỗ trợ](https://haikosclean.haikotek.com/vi/support), hoặc gửi email về [info@haikotek.com](mailto:info@haikotek.com).

## Bản quyền

Haikos Clean là phần mềm độc quyền của **Công ty TNHH HaikoTek** (HaikoTek Company Limited). Kho này chỉ lưu các bản phát hành và theo dõi issue, không chứa mã nguồn.

Bản Mac App Store tuân theo [Apple Standard EULA](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/). Bản Direct tuân theo [Điều khoản sử dụng](https://haikosclean.haikotek.com/vi/terms) và [Chính sách hoàn tiền](https://haikosclean.haikotek.com/vi/refund).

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
