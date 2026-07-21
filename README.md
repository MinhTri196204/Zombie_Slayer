# 🧟 Zombie Slayer

Một game bắn zombie 2D được phát triển với **Unity Engine**. Đây là một dự án hoàn chỉnh với 100 level sẵn có, hệ thống shop, monetization và đồ họa sprite dễ tùy chỉnh.

## ✨ Tính Năng Chính

- **100 Level ** - Sẵn có 100 level đã được thiết kế
- **Hệ Thống Shop** - Mua thêm súng và các vật phẩm
- **Monetization Đa Nền Tảng**
  - Quảng cáo Unity Ads
  - Google AdMob
  - In-App Purchase (IAP) để mua coin
- **Hoạt Ảnh Sprite** - Đồ họa dễ dàng tùy chỉnh lại
- **Tương Thích Đa Nền Tảng** - Chạy trên Mobile và PC
- **Mã Nguồn C#** - Toàn bộ mã dễ học và chỉnh sửa

## 🎮 Các Kiểu Mission

- **Normal** - Tiêu diệt tất cả zombie
- **Survivor** - Chịu đựng tới khi trực thăng đến (xem Level 4)
- **Defense Fence** - Bảo vệ hàng rào khỏi zombie (xem Level 3)
- **Protect Man** - Bảo vệ nhân vật (xem Level 2)

## 📋 Yêu Cầu

- **Unity 2020.3 LTS** hoặc cao hơn
- **Android/iOS SDK** (nếu build cho mobile)
- Các package cần thiết:
  - Unity Ads
  - Google Mobile Ads (AdMob)
  - In-App Purchasing

## 🚀 Bắt Đầu Nhanh

### 1. Setup Game Settings
- Mở scene `Logo`
- Chọn object `Game Mode` trong Hierarchy
- Cấu hình các tham số tại Inspector:
  - **Item Price**: Giá grenade và rocket
  - **FPS Display**: Hiển thị thông tin hệ thống
  - **Reset Data/Unlock All Levels**: Các nút debug

### 2. Tạo Level Mới
- Đặt level parameter trong `Level Wave (Script)`
- Chọn kiểu mission và cấu hình trực thăng

### 3. Setup Súng và Nâng Cấp
- Tìm Gun ID tại: `ZOMBIE_SLAYER/Prefab/Player/Upgrade ID`
- Cấu hình trong `Gun Type ID (Script)`:
  - **Gun Type**: A (handgun) hoặc B (machine gun)
  - **Gun ID**: ID duy nhất cho mỗi súng
  - **Unlock Price**: Giá mở khóa
  - **Max Bullet**: Giới hạn đạn

#### Tham Số Súng Quan Trọng
- **Shooting Method**: Single hoặc Auto
- **Accuracy**: Độ chính xác bắn
- **Rate**: Độ trễ giữa các phát bắn
- **Reload Time**: Thời gian nạp đạn
- **Upgrade Steps**: Số lần có thể nâng cấp

### 4. Setup IAP (In-App Purchase)
- **Vị trí**: Logo scene → Game Mode object → Purchaser (Script)
- Cấu hình các vật phẩm:
  - Item ID (ví dụ: `coin_pack1`)
  - Reward amount (số coin nhận được)
  - Price (giá tiền thực tế)


#### Google AdMob
- **Vị trí**: Logo scene → `Admob Controller (Script)`
- Nhập các ID:
  - Android ID
  - Android Interstitials
  - Android Video
  - iOS IDs (tương tự)

#### Bước Thêm
1. Vào `Window → Google Mobile Ads → Settings`
2. Kích hoạt **Google Ad Manager**
3. Vào `Window → Services`
4. Bật dịch vụ **Ads**
5. Cập nhật package **Advertisement** lên phiên bản **3.4.1**
6. Kích hoạt quảng cáo trong game

## 👾 Cấu Hình Enemy

Tìm enemy prefab tại: `_ZOMBIE_SLAYER_/Prefab/Enemy`

### Tham Số Cơ Bản
- **Walk Speed**: Tốc độ di chuyển
- **Health**: Lượng máu
- **Die FX/Hit FX**: Hiệu ứng khi bị đánh và chết
- **Sound**: Âm thanh ngẫu nhiên (Hit, Die)

### Melee Attack
- **Radius Check**: Tầm kiểm tra mục tiêu
- **Deal Damage**: Sát thương gây ra
- **Critical Percent**: Tỷ lệ tấn công chí mạng (x2 damage)
- **Melee Rate**: Độ trễ giữa các đòn tấn công

## 📁 Cấu Trúc Thư Mục

```
ZOMBIE_SLAYER/
├── ProjectSettings/
│   ├── Packages/      
│   ├── GraphicsSetting
│   └── ...
├── Packages/
│   ├── manifest      
│   ├── packages-lock 
│   └── ...
├── UserSettings/
│   ├── Layouts/
│   ├── EditorUserSettings.asset
│   └── ...
├── Assets/
│   ├── AssetStoreTools/
│   ├── Plugins/
│   └── ...
└── README.md
```




