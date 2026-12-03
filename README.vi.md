# Haikos Clean

Ứng dụng cho máy Mac, tìm và dọn cache, phiên làm việc cũ của AI agent, thư mục build và model AI chạy trên máy mà các công cụ lập trình để lại.

Bạn xem từng mục trước. Hầu hết lần dọn đều chuyển vào Thùng rác, nên nếu chọn nhầm vẫn lấy lại được từ Khôi phục.

![Trang chính Haikos Clean 1.1.0: nút Quét máy này, thẻ gợi ý dọn cache tự tạo lại được, và các mức Dọn đủ chỗ 10, 20, 50 GB. Dữ liệu mẫu, không phải máy thật.](docs/screenshot-vi.png)

Haikos Clean do [Haikotek](https://haikotek.com/en) làm ra. App chạy trên **Mac dùng Apple silicon** và **macOS 12 Monterey trở lên**. Trang này mô tả phiên bản **1.1.0**. App có trên [Mac App Store](https://apps.apple.com/app/haikos-clean/id6823184912). Kho này chỉ dùng để **phát hành và theo dõi issue**; mã nguồn không được công bố ở đây.

[English](README.md)

## App làm gì

App quét phần thừa do công cụ lập trình và công cụ AI để lại, giải thích từng mục, và chỉ chuyển đi những gì bạn chọn. Sau khi quét, màn xem lại gom nhóm kết quả và không đánh dấu sẵn mục nào. Mỗi dòng ghi rõ đó là gì, dọn thì mất gì, và có tự tạo lại được không. Những thư mục được bảo vệ không bao giờ được đưa ra để dọn.

**Trang chính, xem lại và Dọn đủ chỗ**

- Một nút Quét trên Trang chính. Nếu có cache tự tạo lại được, một thẻ gợi ý dọn chúng và mở bảng xem lại trước.
- Dọn đủ chỗ: chọn 10, 20 hoặc 50 GB; Haikos đánh dấu trước những mục an toàn nhất, và nhớ những gì bạn đã lấy lại.
- Dự án cũ: các thư mục tự tạo lại được như `node_modules`, `target`, `.venv` và `.build` trong dự án hơn 60 ngày chưa mở. Mã nguồn được giữ nguyên.

**Công cụ lập trình AI và model chạy trên máy**

- Cache, worktree đã xong, chat cũ và hook mồ côi từ 16 công cụ lập trình AI, gồm Cursor, Claude Code và Codex
- Model AI từ Hugging Face và LM Studio, được liệt kê và không bao giờ đánh dấu sẵn
- Model Ollama chỉ hiện dung lượng, kèm lệnh `ollama rm` để bạn chép — các model này có thể dùng chung file, nên không xoá tay

**Xcode và iOS**

- Dọn sâu Xcode: DerivedData, SwiftUI Previews, Device Support và archive. Archive của bản bạn đã phát hành được khoá, không bị chuyển đi.
- Simulator iOS, giữ 7 ngày trong Lưới an toàn và lấy lại được trong khoảng đó

**JavaScript và các toolchain khác**

- `node_modules`, cùng cache của npm, pnpm, Yarn và Bun
- Kết quả build Next.js (`.next`), Turborepo (`.turbo`) và `dist`
- Cache registry của Cargo và thư mục `target` của Rust
- Cache pip và môi trường ảo Python
- Cache Gradle, system image Android, NDK và AVD
- Cache CocoaPods và thư mục `Pods`
- Cache pub và SDK của Flutter
- Cache Homebrew
- Cache dùng chung của app và công cụ
- File lớn, cũ trên Desktop và trong Tải về, chỉ chuyển khi bạn chọn

**Bản đồ ổ đĩa, Bản đồ dự án, Key bí mật và Khôi phục**

- Bản đồ ổ đĩa cho phần Haikos đã đo, và Bản đồ dự án vẽ mỗi dự án code thành một thanh, nhìn là hiểu
- Tình trạng máy và dung lượng trống trên thanh menu, ở mọi gói
- Key bí mật: 15 nhóm chỗ chứa tệp khoá, chỉ hiện dấu vân tay ngắn, có thể khoá bằng Touch ID. Không bao giờ được đưa vào lần dọn nào.
- Dòng thời gian Khôi phục với nút Lấy lại và số ngày còn lại, cùng Báo cáo tuần

Dự án đang mở trong trình soạn thảo hoặc agent lập trình thì được để yên.

Một số công cụ, chẳng hạn Docker, không dọn được từ trong sandbox của App Store. Với những mục đó, app hiện lệnh Terminal chính thức để bạn tự chạy. File ổ đĩa Docker Desktop dùng không bao giờ bị chuyển vào Thùng rác. Ở bản tải trực tiếp, gói Pro có thể gỡ image không dùng sau khi bạn xác nhận; thứ các lệnh đó xoá thì không lấy lại được.

## Những gì app không bao giờ đụng tới

Những thứ sau không bao giờ được đưa ra để dọn:

- Mã nguồn
- Thư mục `.git`
- File `.env`
- Khoá SSH và GPG
- Keychain
- Thông tin đăng nhập dịch vụ đám mây

## Cài đặt

**Yêu cầu** máy Mac dùng Apple silicon và macOS 12 Monterey trở lên. Tải miễn phí. Bản Mac App Store và bản tải trực tiếp là cùng một app, mỗi cửa hàng một lần mua riêng.

### Mac App Store

[Tải trên Mac App Store](https://apps.apple.com/app/haikos-clean/id6823184912)

### Tải trực tiếp

File `.dmg` đã notarize chưa được phát hành. Khi có, bạn tải được tại [haikosclean.haikotek.com](https://haikosclean.haikotek.com/vi). Hiện tại hãy dùng Mac App Store.

### Homebrew (sắp có)

Trang sản phẩm ghi lệnh sau, dùng được khi file `.dmg` tải trực tiếp và tap `haikotek/tap` đã được phát hành:

```bash
brew install --cask haikotek/tap/haikos-clean
```

Trước mắt, hãy dùng Mac App Store hoặc trang sản phẩm.

Khi cài bằng Homebrew, lệnh `haikos` cũng có trên `PATH`. `haikos clean` in ra kế hoạch rồi thoát, không xoá gì; thêm `--yes` mới chạy thật. Docker không bao giờ nằm trong kế hoạch đó.

## Miễn phí và Pro

Giá dưới đây lấy từ [trang giá](https://haikosclean.haikotek.com/vi/pro) tại ngày 3 tháng 12 năm 2026 (Asia/Saigon). Hãy xem lại trang đó để biết số hiện tại.

Cả hai bản đều có quét, dọn vào Thùng rác, Khôi phục, thư mục được bảo vệ, Key bí mật, dự báo ổ đĩa trên thanh menu, và Desktop & Downloads. Pro là **mua một lần**, có 14 ngày dùng thử tự kết thúc và không bị tính tiền.

| | Mac App Store | Tải trực tiếp |
| --- | --- | --- |
| Giá Pro | 19,99 USD, mua một lần (giá Mỹ; Apple hiện giá theo quốc gia của bạn) | 19 USD, mua một lần (thuế hoặc VAT có thể được cộng thêm) |
| Giấy phép | Pro trên mọi máy Mac đăng nhập Tài khoản Apple của bạn, chia sẻ trong Gia đình tối đa 5 người | Một giấy phép cho tối đa 3 máy Mac, không gia hạn |
| Dùng thử | 14 ngày, một lần cho mỗi Tài khoản Apple | 14 ngày, một lần cho mỗi máy |
| Mức dọn miễn phí | Cache tự tạo lại được thì không giới hạn; phần còn lại tối đa 5 GB mỗi 30 ngày | Không giới hạn dung lượng dọn |
| Dọn đủ chỗ ở gói miễn phí | 3 lần | Xem được kế hoạch; Pro mới chạy |
| Hoàn tiền | Qua Apple tại [reportaproblem.apple.com](https://reportaproblem.apple.com) | Hoàn đủ trong 30 ngày: gửi email [info@haikotek.com](mailto:info@haikotek.com) từ địa chỉ trên biên nhận |

Lần mua gắn với cửa hàng: mua trên App Store thì mở khoá bản App Store; giấy phép tải trực tiếp thì mở khoá bản tải trực tiếp.

Pro thêm dọn không giới hạn, Dọn đủ chỗ bao nhiêu lần cũng được, lưu bản sao chat AI cho mọi dự án, Nén dự án không giới hạn, che một key ngay trong tệp, quy tắc dọn của riêng bạn, và một lời giải thích ngắn trên mỗi dòng. Kiểm tra hằng tuần của Autopilot, kế hoạch tuần đã lưu và Agent Bridge (sau khi bạn xác nhận) chỉ có ở gói Pro của bản tải trực tiếp.

## Quyền riêng tư

Quét và dọn chạy ngay trên máy Mac của bạn. File, tên file và kết quả quét không bao giờ bị tải lên. Không cần tài khoản, không analytics, không quảng cáo, không theo dõi.

App có thể tải một thông báo sản phẩm ngắn theo ngôn ngữ của bạn, và chỉ gửi phản hồi khi bạn chủ động gửi. Bản App Store không bao giờ xin Toàn quyền truy cập đĩa; app hỏi một lần để chọn thư mục Home. Bản tải trực tiếp còn kiểm tra giấy phép khi bạn bắt đầu, và mỗi ngày kiểm tra một file phiên bản, không chứa thông tin về bạn. Không có file dự án nào được gửi đi. Giao dịch trên App Store được StoreKit xác nhận ngay trên máy.

Chi tiết: [Chính sách quyền riêng tư](https://haikosclean.haikotek.com/vi/privacy).

## Báo lỗi

Hãy [mở một issue](https://github.com/HaikoTek/haikos-clean-app/issues/new) trên kho này. Một báo cáo ngắn là đủ nếu có:

- Phiên bản app (Haikos Clean → Giới thiệu về Haikos Clean)
- Phiên bản macOS
- Bạn đang dùng bản nào: Mac App Store, tải trực tiếp, hay Homebrew
- Các bước tái hiện, và bạn kỳ vọng điều gì

Đừng dán khoá bí mật, nội dung file `.env`, mã giấy phép, hoặc toàn bộ bản ghi chat.

## Góp ý

Dùng **Gửi góp ý** trong app, hoặc email [info@haikotek.com](mailto:info@haikotek.com). Ý tưởng tính năng và câu hỏi hỗ trợ cũng gửi được ở đó.

## Giấy phép

Haikos Clean là ứng dụng độc quyền của CÔNG TY TNHH HAIKOTEK (HAIKOTEK COMPANY LIMITED). Kho này dùng để phát hành và theo dõi issue, không chứa mã nguồn.

Bản Mac App Store tuân theo [Thoả thuận cấp phép ứng dụng được cấp phép của Apple](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/). Bản tải trực tiếp tuân theo [Điều khoản](https://haikosclean.haikotek.com/vi/terms) và [Chính sách hoàn tiền](https://haikosclean.haikotek.com/vi/refund) trên trang sản phẩm.

## Liên kết

- [Trang sản phẩm](https://haikosclean.haikotek.com/vi)
- [Bài hướng dẫn](https://haikosclean.haikotek.com/vi/blog)
- [Bảng giá](https://haikosclean.haikotek.com/vi/pro)
- [Chính sách quyền riêng tư](https://haikosclean.haikotek.com/vi/privacy)
- [Điều khoản](https://haikosclean.haikotek.com/vi/terms)
- [Hỗ trợ](https://haikosclean.haikotek.com/vi/support)
- [Mac App Store](https://apps.apple.com/app/haikos-clean/id6823184912)
- [Haikotek](https://haikotek.com/en)
- Email: [info@haikotek.com](mailto:info@haikotek.com)
