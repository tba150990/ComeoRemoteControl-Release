# Comeo Remote Control

Bộ giải pháp điều khiển máy tính Windows từ xa độ trễ thấp đa nền tảng (**Windows Host `v0.6.27`**, **Windows Client `v0.6.19`**, **iPadOS / iOS `v0.6.19` Build 79**, **Android / Tablet `v0.6.18`**), kết hợp **Comeo Direct LAN / VPN** (`TCP 23580` / `UDP+FEC 23582`), **Sunshine / Moonlight** (`120–144Hz`) và **Windows RDP** (`FreeRDP 3.33.1`, `TCP 3389`).

> **Bản quyền:** Copyright © 2026 **@tba150990** (<https://github.com/tba150990>).  
> **Miễn trừ trách nhiệm:** Phần mềm được cung cấp theo nguyên trạng (**"AS IS"**). Người dùng tự chịu mọi rủi ro khi cài đặt và sử dụng — xem chi tiết tại [`LICENSE`](LICENSE) và [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

---

## Tải xuống bản mới nhất (`latest`)

Kênh phát hành công khai & cập nhật tự động: <https://github.com/tba150990/ComeoRemoteControl-Release/releases/tag/latest>

| Nền tảng | Phiên bản | Tệp cài đặt | Ghi chú |
| :--- | :--- | :--- | :--- |
| **Windows Host (PC bị điều khiển)** | `v0.6.27` | `Comeo-DirectHost-Setup-v0.6.27.exe` / `Comeo-DirectHost-Windows-Setup-v0.6.27.zip` | Kèm driver màn hình ảo `MttVDD`, Sunshine & tự động kiểm tra cập nhật |
| **Windows Client (PC điều khiển)** | `v0.6.19` | `ComeoRemoteControl-Windows-Client-v0.6.19.exe` / `Comeo-WindowsClient-v0.6.19.zip` | Chạy trực tiếp (`.NET 4.x`), tự tải & thay thế cập nhật |
| **Android / Tablet (`arm64-v8a`)** | `v0.6.18` | `ComeoRemoteControl-0.6.18-android-arm64.apk` | Tích hợp `AppUpdater` tự tải & cài APK mới |
| **iPadOS / iOS (Unsigned IPA)** | `v0.6.19` (Build `79`) | `ComeoRemoteControl-0.6.19-build79-iPad-unsigned.ipa` | Cài qua Sideloadly / AltStore / SideStore / TrollStore; kiểm tra cập nhật trong app |

---

## Tính năng chính

- **Comeo Direct LAN / VPN (`TCP 23580` & `UDP+FEC 23582`):**
  - Mã hóa/giải mã phần cứng **HEVC (H.265)**, **H.264** (Intel QSV / NVIDIA NVENC / MediaCodec / VideoToolbox / Windows Media Foundation) và **JPEG Zero-Alloc**.
  - Truyền tải `UDP + Grouped XOR FEC` cổng `23582` kèm nhịp giữ kết nối `TCP 500ms` và HUD FPS/Mbps thời gian thực.
  - Âm thanh `48kHz PCM` stereo độ trễ thấp (chọn phát ở Client / Host / Cả 2 / Tắt), Clipboard 2 chiều và truyền tệp 2 chiều tới `Downloads\Comeo-Files`.
- **Quản lý Màn hình ảo `MttVDD` (`60–240Hz`) & La bàn 8 hướng:**
  - Thêm/gỡ màn hình ảo, tùy chỉnh độ phân giải và sắp xếp vị trí màn hình phụ theo lưới `3×3` (8 vị trí xung quanh màn chính, gồm cả 4 góc).
- **Bảo mật & Điều khiển PC nâng cao:**
  - **Màn hình riêng tư (Privacy Curtain)**, khóa nhanh `Win+L`, gắn lại Console session, khóa quyền tắt Remote chỉ cho phép thao tác vật lý trên PC.
  - Hỗ trợ **Multi-PC Switcher** điều khiển nhiều PC cùng lúc.
- **Tích hợp Sunshine / Moonlight & Windows RDP:**
  - Ghép đôi PIN Sunshine 1-chạm qua LAN và mở nhanh Moonlight (`moonlight://`) hoặc Windows RDP (`FreeRDP 3.33.1` + `OpenSSL 3.3.2`).
- **Tự động cập nhật từ Server (`ComeoRemoteControl-Release`):**
  - Cả 4 nền tảng (Android APK, Windows Host `.exe`, Windows Client `.exe`, iPadOS/iOS `.ipa`) đều kiểm tra phiên bản mới từ GitHub Release `latest` khi khởi động hoặc theo yêu cầu.
- **Song ngữ Tiếng Việt / English (`VI / EN`)** trên toàn bộ ứng dụng.

---

## Bản quyền, Giấy phép & Miễn trừ trách nhiệm

- **Chủ sở hữu bản quyền:** Copyright © 2026 **@tba150990** (<https://github.com/tba150990>).
- **Thành phần bên thứ ba:** FreeRDP 3.33.1 (Apache 2.0), OpenSSL 3.3.2 (Apache 2.0), Virtual-Display-Driver / MttVDD (MIT), parsec-vdd v0.45.1 & Nefarius `nefconw` (MIT), Sunshine / Moonlight (GPLv3), aFreeRDP JNI (MPL-2.0), AndroidX/Compose/Kotlin (Apache 2.0), cJSON (MIT), uriparser & ios-cmake (BSD 3-Clause), libpng (PNG Reference License), SQLCipher (Zetetic BSD-style).
- **Miễn trừ trách nhiệm:** Phần mềm được cung cấp **"AS IS"**, không kèm bảo đảm. Xem đầy đủ tại [`LICENSE`](LICENSE) và [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
