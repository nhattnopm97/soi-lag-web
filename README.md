# Soi Lag — Landing Page & Privacy Policy

Trang web tĩnh phục vụ giới thiệu ứng dụng **Soi Lag** (`com.phanmanhnhat.soilag`) và cung cấp đường dẫn **Privacy Policy** công khai cho Google Play Console.

## Các tệp

- `index.html`: Trang giới thiệu và hỏi đáp.
- `huong-dan.html`: Hướng dẫn sử dụng. App mở trang này từ tab Cài đặt.
- `co-gi-moi.html`: Thay đổi trong từng phiên bản. Mỗi lần ra bản mới, thêm một mục ở trên cùng và đổi số phiên bản trong `index.html`.
- `privacy.html`: Chính sách quyền riêng tư (Việt/Anh), dùng cho Google Play và trong app.
- `ads-config.json`: Điều khiển quảng cáo của app từ bản 1.1, xem bên dưới.

## Điều khiển quảng cáo

App tải `ads-config.json` mỗi lần mở. Sửa tệp này rồi push là app đổi theo, không cần ra bản mới.

- `adsEnabled`: đặt `false` để tắt hết quảng cáo.
- `useTestAds`: giữ `true` khi còn thử nghiệm. Đặt `false` để chạy quảng cáo thật.
- `androidBannerUnitId`: ID đơn vị quảng cáo banner của Soi Lag trong AdMob.
- `minAppVersionCodeForRealAds`: chỉ các bản từ `versionCode` này trở lên mới chạy quảng cáo thật. Đặt bằng `versionCode` của bản đầu tiên có AdMob App ID thật.

App chỉ chạy quảng cáo thật khi bản phát hành cũng đã có AdMob App ID thật (`admobAppId` trong `soi-lag/app/build.gradle.kts`). Thiếu một điều kiện thì app hiện quảng cáo thử nghiệm.

## Host lên GitHub Pages

1. Tạo repo **Public** trống tên `soi-lag-web` tại `https://github.com/new` (không tick README/.gitignore).
2. Push lên nhánh `main`:
   ```bash
   cd /Users/phanmanhnhat/remote-device-workspace/soi-lag-web
   git push -u origin main
   ```
3. Trên GitHub vào **Settings → Pages → Deploy from a branch** → chọn **`main`** (`/ (root)`) → **Save**.
4. Link dùng cho Google Play Console:
   - Trang chủ: `https://nhattnopm97.github.io/soi-lag-web/`
   - **Privacy Policy URL:** `https://nhattnopm97.github.io/soi-lag-web/privacy.html`
