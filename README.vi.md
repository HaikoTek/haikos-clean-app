<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/hero-dark-vi.png">
    <source media="(prefers-color-scheme: light)" srcset="docs/images/hero-light-vi.png">
    <img src="docs/images/hero-light-vi.png" width="900" alt="Haikos Clean, ứng dụng dọn ổ đĩa cho lập trình viên trên macOS. Trang chính sau khi quét cho thấy lấy lại được 28,3 GB an toàn. Dữ liệu mẫu.">
  </picture>
</p>

# Haikos Clean

Haikos Clean là ứng dụng giúp lập trình viên giải phóng dung lượng trên máy Mac. App tìm cache, thư mục build, phiên chat cũ của AI agent và model AI chạy trên máy mà Cursor, Claude Code, Codex, Xcode, npm hay Docker để lại, giải thích từng mục là gì, và chỉ chuyển vào Thùng rác những gì bạn chọn.

Phiên bản 1.1.3. Tải miễn phí. Chạy trên Mac Apple silicon và Intel, macOS 12 Monterey trở lên. Do [Haikotek](https://haikotek.com/en) phát triển.

[Tải trên Mac App Store](https://apps.apple.com/app/haikos-clean/id6823184912) | [Tải trực tiếp](https://github.com/HaikoTek/haikos-clean-app/releases/latest) | [Trang chủ](https://haikosclean.haikotek.com/vi) | [English](README.md)

Kho này dùng để phát hành bản cài và nhận báo lỗi. Mã nguồn của app không được công bố ở đây.

## Vì sao dân lập trình cần nó

Máy Mac dùng để code đầy rất nhanh, mà phần lớn lại chẳng phải việc của bạn: `node_modules` trong những dự án mấy tháng chưa mở, DerivedData của Xcode, simulator, cache của trình quản lý gói, dữ liệu Docker, và hàng chục GB do công cụ AI bỏ lại. macOS gom phần lớn số này vào mục "Dữ liệu hệ thống", nhìn vào cũng không biết là gì.

Haikos Clean quét những tệp đó, gom theo dự án và công cụ, rồi nói rõ bằng lời dễ hiểu:

- mục này là gì, công cụ nào tạo ra
- chiếm bao nhiêu dung lượng
- dọn đi thì mất gì
- có tự tạo lại được không

Bạn chưa xác nhận thì chưa có gì bị chuyển đi.

## App dọn được gì

**Công cụ lập trình AI**

- Cache và log, worktree đã xong, chat cũ, hook và cấu hình MCP mồ côi của Cursor, Claude Code, Codex, Windsurf, Gemini CLI, Copilot CLI, Qwen Code và nhiều công cụ AI khác
- Model AI tải từ Hugging Face và LM Studio, có trong danh sách nhưng không bao giờ được đánh dấu sẵn
- Model Ollama chỉ hiện dung lượng, kèm lệnh `ollama rm` để bạn tự chạy, vì các model Ollama dùng chung tệp với nhau

**Xcode và iOS**

- DerivedData, SwiftUI Previews, Device Support, archive và Simulator iOS
- Archive của những bản bạn đã phát hành luôn được khoá lại
- Simulator và archive nằm 7 ngày trong Lưới an toàn rồi mới bị xoá

**JavaScript, Python, Rust và mobile**

- `node_modules` trong dự án đang nghỉ, cùng cache của npm, pnpm, Yarn và Bun
- Kết quả build như `.next`, `.turbo` và `dist`
- Cache pip và môi trường ảo Python (`.venv`)
- Cache registry của Cargo và thư mục `target` của Rust
- Cache Gradle, system image Android, NDK và máy ảo Android
- Cache CocoaPods và thư mục `Pods`, cache pub của Flutter, cache Homebrew

**Docker**

- Cho biết Docker đang chiếm bao nhiêu chỗ, kèm lệnh chính thức của Docker để giải phóng
- `Docker.raw`, tệp ổ đĩa mà Docker Desktop dùng, không bao giờ bị di chuyển
- Image Docker do chính Docker xoá nên không lấy lại được. Lần nào app cũng hỏi bạn trước.

**Màn hình nền và Tải về**

- Tệp lớn, tệp cũ và bộ cài không còn dùng tới, chỉ chuyển đi khi bạn chọn

## App giữ an toàn cho máy bạn thế nào

- **Xem trước rồi mới dọn.** Bảng xem lại liệt kê từng mục với đường dẫn đầy đủ, dung lượng và cách nó tự tạo lại. Bạn chưa xác nhận thì chưa có gì bị chuyển đi.
- **Không bao giờ đưa ra để dọn:** mã nguồn, thư mục `.git`, tệp `.env`, khoá SSH và GPG, Keychain và thông tin đăng nhập dịch vụ đám mây.
- **Không đụng vào việc đang làm.** Dự án đang mở trong trình soạn thảo hoặc agent lập trình sẽ được bỏ qua.
- **Vào Thùng rác, lấy lại được.** Mỗi lần dọn đều có biên nhận. Bạn lấy lại cả lần dọn hoặc chỉ một mục trong Lịch sử hoàn tác. Khôi phục miễn phí ở mọi gói.
- **Cẩn thận với chat AI.** Chat không tự tạo lại được, nên app gợi ý lưu một bản sao trước, có che key.
- **Key được giữ kín.** Mục Bảo vệ liệt kê tệp khoá và key lỡ dán vào chat AI bằng một dấu vân tay ngắn, không bao giờ hiện giá trị. Bạn có thể khoá danh sách này bằng Touch ID.

## Giao diện

Mọi màn hình dưới đây dùng dữ liệu mẫu.

<p align="center">
  <img src="docs/screenshot-vi.png" width="800" alt="Trang chính sau khi quét: lấy lại được 28,3 GB an toàn, có thanh dung lượng ổ đĩa và các thẻ phần còn lại, app ít khi mở, sức khoẻ máy. Dữ liệu mẫu.">
</p>

<p align="center">
  <img src="docs/images/projects-vi.png" width="800" alt="Màn Dự án: 8 dự án trên máy, công cụ để lại 34,3 GB, liệt kê các thư mục build như node_modules, target và .venv theo đường dẫn và dung lượng. Dữ liệu mẫu.">
</p>

<p align="center">
  <img src="docs/images/ai-tools-vi.png" width="800" alt="Màn Công cụ AI: 12,3 GB từ 12 công cụ AI, gồm bộ đệm, nhánh làm việc đã xong, chat cũ và hook mồ côi của Cursor, Claude Code, Codex và các công cụ khác. Dữ liệu mẫu.">
</p>

<p align="center">
  <img src="docs/images/clean-review-vi.png" width="800" alt="Xem lại trước khi dọn: giải phóng khoảng 28,3 GB, chuyển vào Thùng rác, mỗi mục ghi rõ cách tự tạo lại, có nút Huỷ và nút Chuyển vào Thùng rác. Dữ liệu mẫu.">
</p>

<p align="center">
  <img src="docs/images/restore-vi.png" width="800" alt="Lịch sử hoàn tác: đã dọn 10,5 GB trong 30 ngày qua, mỗi lần dọn có nút Lấy lại và số ngày còn lại trong Lưới an toàn. Dữ liệu mẫu.">
</p>

## Cài đặt

**Yêu cầu:** macOS 12 Monterey trở lên, máy Mac Apple silicon hoặc Intel.

### Mac App Store

[Tải Haikos Clean trên Mac App Store](https://apps.apple.com/app/haikos-clean/id6823184912). Bản App Store không bao giờ xin Toàn quyền truy cập ổ đĩa, chỉ hỏi bạn chọn thư mục Home một lần.

### Homebrew

```bash
brew install --cask haikotek/tap/haikos-clean
```

Cập nhật bằng `brew upgrade --cask haikos-clean`, gỡ bằng `brew uninstall --cask haikos-clean`.

### Tải trực tiếp

Tải tệp `.dmg` đã ký và được Apple notarize ở [bản phát hành mới nhất](https://github.com/HaikoTek/haikos-clean-app/releases/latest), mở ra rồi kéo Haikos Clean vào Applications. App tự kiểm tra bản mới (Haikos Clean > Kiểm tra bản cập nhật) và chỉ cài bản cập nhật có chữ ký của Haikotek.

Bản App Store và bản tải trực tiếp là cùng một app. Mỗi cửa hàng mua riêng.

## Dòng lệnh

Khi cài bằng Homebrew, lệnh `haikos` có sẵn trên `PATH`.

```bash
haikos scan            # liệt kê những gì tìm thấy
haikos clean           # in kế hoạch rồi thoát, không xoá gì
haikos clean --yes     # chạy kế hoạch
```

Docker không bao giờ nằm trong kế hoạch đó. `haikos mcp` cho agent lập trình hỏi xem dọn gì là an toàn, qua bốn công cụ chỉ đọc. Agent hỏi được, nhưng không xoá được.

## Miễn phí và Pro

App tải miễn phí. Gói miễn phí có 3 lần quét đầy đủ mỗi tháng và 5 GB dọn dẹp mỗi 30 ngày, giống nhau trên App Store và bản tải trực tiếp. Lần dọn đầu tiên luôn chạy trọn vẹn. Khôi phục, thư mục được bảo vệ, danh sách Key bí mật và dự báo ổ đĩa trên thanh menu vẫn miễn phí.

Pro bỏ mọi giới hạn và thêm các tính năng như dọn Docker và pnpm, lưu bản sao chat cho mọi dự án, và Autopilot ở bản tải trực tiếp. Pro mua một lần, không phải gói thuê bao, và bản nào cũng được dùng thử miễn phí 14 ngày. Xem giá hiện tại ở [trang giá](https://haikosclean.haikotek.com/vi/pro).

## Quyền riêng tư

Quét và dọn đều chạy ngay trên máy Mac của bạn. Tệp, tên tệp và kết quả quét không bao giờ bị tải lên. Không cần tài khoản, không analytics, không theo dõi. Mục Cài đặt > Mạng liệt kê mọi kết nối app tạo ra. Đọc thêm [Chính sách quyền riêng tư](https://haikosclean.haikotek.com/vi/privacy).

## Câu hỏi thường gặp

**Haikos Clean là gì?**
Ứng dụng dọn máy Mac dành cho lập trình viên. App tìm cache, thư mục build, phần thừa của công cụ AI và model chạy trên máy do công cụ lập trình để lại, rồi chuyển những mục bạn chọn vào Thùng rác.

**Xoá `node_modules` bằng Haikos Clean có an toàn không?**
Có, với những dự án bạn không còn làm. Thư mục được chuyển vào Thùng rác, và `npm install` sẽ tạo lại khi bạn mở dự án. Dự án đang mở trong trình soạn thảo sẽ được bỏ qua.

**Có dọn được DerivedData của Xcode không?**
Được. DerivedData là thư mục build của Xcode. Lần build sau Xcode tự tạo lại, chỉ chậm hơn một chút ở lần đó.

**App có xoá code, `.git` hay tệp `.env` của tôi không?**
Không. Mã nguồn, thư mục `.git`, tệp `.env`, khoá SSH và GPG, Keychain và thông tin đăng nhập dịch vụ đám mây không bao giờ được đưa ra để dọn.

**Dọn xong mà dung lượng trống không đổi?**
Đồ trong Thùng rác vẫn chiếm chỗ. Khi đã chắc chắn, hãy dọn sạch Thùng rác. Sau bước đó thì không khôi phục được nữa.

**App có tải tệp của tôi lên mạng không?**
Không. Mọi thứ chạy trên máy Mac của bạn.

**Pro có phải trả tiền hằng tháng không?**
Không. Pro mua một lần, cả trên Mac App Store lẫn bản tải trực tiếp.

**Haikos Clean có phải mã nguồn mở không?**
Không. Đây là ứng dụng độc quyền. Kho này chỉ dùng để phát hành và nhận báo lỗi.

## Báo lỗi

[Mở một issue](https://github.com/HaikoTek/haikos-clean-app/issues/new) và ghi kèm:

- phiên bản app (Haikos Clean > Giới thiệu Haikos Clean)
- phiên bản macOS
- bạn cài app từ đâu: Mac App Store, tải trực tiếp hay Homebrew
- các bước để lỗi xuất hiện lại, và bạn mong đợi điều gì

Đừng dán key, nội dung tệp `.env`, mã giấy phép hay toàn bộ nội dung chat.

Có câu hỏi hoặc ý tưởng, bạn dùng Gửi góp ý trong app hoặc email [info@haikotek.com](mailto:info@haikotek.com).

## Liên kết

- [Trang chủ](https://haikosclean.haikotek.com/vi)
- [Bài hướng dẫn](https://haikosclean.haikotek.com/vi/blog)
- [Hỗ trợ](https://haikosclean.haikotek.com/vi/support)
- [Bảng giá](https://haikosclean.haikotek.com/vi/pro)
- [Chính sách quyền riêng tư](https://haikosclean.haikotek.com/vi/privacy)
- [Điều khoản](https://haikosclean.haikotek.com/vi/terms) và [Chính sách hoàn tiền](https://haikosclean.haikotek.com/vi/refund)
- [Ghi chú phát hành 1.1.3](docs/releases/v1.1.3.md) và [tất cả bản phát hành](https://github.com/HaikoTek/haikos-clean-app/releases)
- [Mac App Store](https://apps.apple.com/app/haikos-clean/id6823184912)

## Giấy phép

Haikos Clean là phần mềm độc quyền của CÔNG TY TNHH HAIKOTEK. Bản Mac App Store tuân theo [Thoả thuận cấp phép người dùng cuối của Apple](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/). Bản tải trực tiếp tuân theo [Điều khoản](https://haikosclean.haikotek.com/vi/terms) trên trang chủ.
