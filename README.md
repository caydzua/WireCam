# WireCam

Ứng dụng riêng truyền camera iPhone sang ứng dụng Windows qua cáp USB. Không dùng CamLink, Camo, PeerJS hay máy chủ video.

## Cách hoạt động

- Ứng dụng iPhone mở camera, nén từng khung hình JPEG và nghe TCP trên cổng `39001` khi app đang mở.
- Ứng dụng Windows dùng Apple USBMux để tạo đường TCP qua cáp USB tới cổng đó, rồi hiện hình trong cửa sổ WireCam.
- Video không đi lên mạng. Windows cần Apple Mobile Device support (có trong Apple Devices/iTunes) để nhận iPhone qua USB; đây là trình điều khiển của Apple.

## Yêu cầu để chạy

- iPhone: iOS app cần được cài/ký bằng Xcode trên máy Mac. Máy hiện tại là Windows nên chưa thể tạo bản `.ipa` đã ký tại đây.
- Windows: Windows 10/11, Apple Devices hoặc iTunes để cài driver USB của Apple.
- Cáp USB hỗ trợ dữ liệu. Khi iPhone hỏi **Trust This Computer?**, chọn **Trust**.

## Mã nguồn

- `iOS/WireCamApp.swift`: giao diện iPhone và camera sender.
- `iOS/WireCam.xcodeproj`: project mở bằng Xcode.
- `Windows/WireCam.Windows.csproj`, `MainWindow.xaml`, `MainWindow.xaml.cs`: ứng dụng xem ảnh.
- `Windows/UsbMuxClient.cs`: kết nối USBMux của Apple và chuyển tiếp cổng TCP.

## Trạng thái

Đây là bản MVP mã nguồn. Chưa biên dịch hay kiểm thử trên iPhone/Windows trong môi trường này; cần máy Mac có Xcode để ký/cài app iPhone và iPhone thật để xác minh đường USBMux.

## Build

1. Trên Mac, mở `iOS/WireCam.xcodeproj`, chọn iPhone làm thiết bị chạy, đặt Bundle Identifier riêng và chọn tài khoản ký trong **Signing & Capabilities**.
2. Nhấn **Run** để cài app WireCam lên iPhone.
3. Trên Windows, cài .NET 8 SDK và Apple Devices (hoặc iTunes) để có Apple Mobile Device support; mở `Windows/WireCam.Windows.csproj` bằng Visual Studio rồi chạy.
4. Mở WireCam trên iPhone, cắm cáp, chọn **Trust This Computer** nếu được hỏi, rồi nhấn **Kết nối iPhone qua USB** trên Windows.

Windows viewer và iPhone sender đều là app WireCam. Thành phần Apple Devices chỉ cung cấp driver USB của Apple để Windows nhận iPhone.
