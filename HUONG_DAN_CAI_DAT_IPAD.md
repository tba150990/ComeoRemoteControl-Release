# Hướng dẫn cài đặt & sử dụng Comeo Remote Control trên iPadOS / iOS (`v0.6.20`)

Ứng dụng **Comeo Remote Control iPadOS/iOS `v0.6.20` (Build `80`)** hỗ trợ đồng bộ tính năng với Android & Windows Client: **Comeo Direct LAN / VPN (`TCP 23580`, `UDP+FEC 23582`)**, giải mã phần cứng **VideoToolbox HEVC (H.265) / H.264**, **Sunshine / Moonlight (`120–144Hz`)**, **Windows RDP (`FreeRDP 3.33.1`, `TCP 3389`)**, tự động đăng nhập theo từng máy, quét mạng LAN & OpenVPN/Tailscale (`UDP 23581`), điều khiển màn hình ảo `MttVDD` (la bàn 8 vị trí gồm 4 góc), Privacy Screen, âm thanh `48kHz`, truyền tệp 2 chiều và **kiểm tra cập nhật trực tiếp từ Server**.

> **Bản quyền:** Copyright © 2026 **@tba150990** (<https://github.com/tba150990>).  
> **Miễn trừ trách nhiệm:** Phần mềm cung cấp theo nguyên trạng (**"AS IS"**). Người dùng tự chịu toàn bộ rủi ro khi cài đặt và sử dụng; xem chi tiết tại [`LICENSE`](LICENSE) và mục **?** -> **Phiên bản & Giấy phép** trong ứng dụng.

---

## 1. Chuẩn bị trước khi cài

### Trên máy tính Windows mục tiêu (Host):
1. **Bật Comeo Direct LAN Host (`v0.6.27`)** *(khuyên dùng — mượt 60–144Hz, hỗ trợ HEVC/H.264, âm thanh & màn phụ ảo)*:
   - Tải và chạy `Comeo-DirectHost-Setup-v0.6.27.exe` (hoặc giải nén `Comeo-DirectHost-Windows-Setup-v0.6.27.zip` và chạy `Install-ComeoDirectHost.bat` để cài cố định, hoặc `Run-Portable-Now.bat` để chạy ngay).
   - Trong tab **Tài khoản & Thiết bị**, tạo sẵn **Tài khoản & Mật khẩu Comeo Remote** (hoặc dùng tài khoản mặc định và đổi mật khẩu ngay).
   - Nếu cần thêm màn hình mở rộng, mở tab **Màn hình phụ** để cài/tạo màn hình ảo `MttVDD`.
2. **Bật Windows Remote Desktop (RDP)** *(tùy chọn dự phòng)*:
   - Vào **Settings -> System -> Remote Desktop -> ON** (cổng mặc định `3389`).

### File `.ipa`:
- Tải file `ComeoRemoteControl-0.6.20-build80-iPad-unsigned.ipa` tại:  
  <https://github.com/tba150990/ComeoRemoteControl-Release/releases/tag/latest>

---

## 2. Cách cài `.ipa` lên iPad / iPhone

> File `.ipa` là bản **Unsigned** để bạn tự ký bằng Apple ID cá nhân hoặc cài trực tiếp qua TrollStore.

### Cách A: Sideloadly (Windows / macOS)
1. Tải [Sideloadly](https://sideloadly.io/), cắm iPad/iPhone qua cáp USB và nhấn **Tin cậy (Trust)**.
2. Kéo file `ComeoRemoteControl-0.6.20-build80-iPad-unsigned.ipa` vào Sideloadly.
3. Nhập Apple ID -> nhấn **Start**.
4. Trên iPad, vào **Cài đặt -> Cài đặt chung -> Quản lý VPN & Thiết bị** -> **Tin cậy** chứng chỉ Apple ID của bạn.

### Cách B: TrollStore *(iOS / iPadOS hỗ trợ CoreTrust)*
- Mở trực tiếp file `.ipa` bằng **TrollStore** -> cài vĩnh viễn, không cần gia hạn sau 7 ngày.

### Cách C: AltStore / SideStore
- Mở file `.ipa` bằng **AltStore** hoặc **SideStore** trên iPad và chọn cài đặt.

---

## 3. Cập nhật phiên bản mới trực tiếp trong ứng dụng
- Mỗi khi mở ứng dụng, `AppUpdater` tự kiểm tra bản phát hành mới nhất từ `tba150990/ComeoRemoteControl-Release`.
- Nếu có bản mới, banner **Có bản cập nhật mới** sẽ xuất hiện ở đầu màn hình chính; bạn cũng có thể vào **Cài đặt -> Thông tin ứng dụng -> Kiểm tra cập nhật từ Server** và bấm **Tải IPA** để mở trực tiếp file cài đặt mới.

---

## 4. Thiết lập & Kết nối nhanh
1. Lần đầu mở app, bấm **Cho phép (Allow)** quyền **Mạng cục bộ (Local Network)** để quét PC trong LAN / VPN.
2. Nhấn **+ Thêm máy**, điền IP hoặc nhấn **Quét LAN/VPN (`UDP 23581`)** để tự nhận diện PC.
3. Chạm vào thẻ máy để **Smart Connect** (`Comeo Direct LAN -> RDP`), hoặc chọn nút **Comeo**, **Moonlight**, hoặc **RDP**.
4. Thư mục nhận tệp mặc định trên PC Host là `%USERPROFILE%\Downloads\Comeo-Files`.
