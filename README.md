# 🖐️ HAND GESTURE FOR CURSOR CONTROL

## 1️⃣ Giới thiệu
Dự án **Hand Gesture for Cursor Control** cho phép người dùng điều khiển con trỏ chuột máy tính thông qua các **cử chỉ tay** được nhận diện từ webcam trong **thời gian thực**.  
Hệ thống sử dụng mô hình nhận diện bàn tay có sẵn của **Google MediaPipe**, không yêu cầu huấn luyện mô hình mới.

---

## 2️⃣ Chức năng
Hệ thống hỗ trợ các thao tác chuột cơ bản thông qua cử chỉ tay:
- 🖱️ **Di chuyển con trỏ chuột** theo ...
- 👆 **Click chuột** (trái / phải / double click): ...
- ✋ **Kéo – thả (Drag & Drop)**: ...
- 🔄 **Cuộn chuột (Scroll)**: ...

---

## 3️⃣ Tổng quan Hệ thống
- 🏗 **Mô hình**: MediaPipe Hand Landmarker (`hand_landmarker.task`)
- 💻 **Ngôn ngữ**: Python
- 📷 **Xử lý ảnh**: OpenCV
- 🖱️ **Điều khiển chuột**: PyAutoGUI
- 🧠 **Quản lý logic**: State Machine(`state_machine.py`)

### 💠 Luồng xử lý
- Webcam → Hand Landmarker → Xử lý cử chỉ → Quản lý trạng thái → Hành động chuột
### 💠 Cấu trúc thư mục
```
hand_gesture_mouse/
│
├── 📁 src/
│   ├── main.py                 # File chạy chính
│   │
│   ├── 📁 capture/            # Mở camera & MediaPipe
│   │   ├── camera.py
│   │   └── hand_initializer.py
│   │
│   ├── 📁 movement/           # di chuyển & smoothing
│   │   ├── screen_mapper.py
│   │   └── smoothing.py
│   │
│   ├── 📁 actions/            
│   │   ├── distance_calc.py
│   │   ├── click.py            # click trái/phải/double
│   │   ├── drag.py             # kéo-thả
│   │   └── scroll.py           # cuộn
│   │
│   ├── 📁 state/              # Quản lý trạng thái
│   │   └── state_machine.py
│   │
│   └── 📁 utils/
│       └── config.py          # Tham số, threshold, EMA
├── 📁 models/              
│   └── hand_landmarker.task   # MediaPipe Hand Landmarker   
├── 📁 images/
├── README.md                  # Mô tả sản phẩm
├── requirements.txt           # Danh sách thư viện cần cài
└── .gitignore                 # Loại trừ file không cần commit

```

---

## 4️⃣ Hướng dẫn Cài đặt

### 💠 Yêu cầu hệ thống
- Python 3.9 trở lên
- Webcam hoạt động ổn định
- pip

---

### 💠 Clone dự án
```bash
git clone ....
cd ...
```

### 💠 Cài đặt môi trường ảo và các thư viện cần thiết
```bash
# Tạo môi trường ảo
python -m venv venv

# Kích hoạt môi trường ảo
# Trên Windows
.\venv\Scripts\activate
# Trên macOS/Linux
source venv/bin/activate

# Cài đặt các thư viện cần thiết
pip install -r requirements.txt
```

### 💠 Chạy chương trình
```bash
python src/main.py
```
Sau khi chạy, webcam sẽ được bật và hệ thống bắt đầu nhận diện cử chỉ tay để điều khiển con trỏ chuột.

## 5️⃣ Hiệu năng & Đánh giá
ví dụ:
- Tốc độ xử lý: ~25–30 FPS
- Độ trễ: < 100ms
- Độ chính xác nhận diện cử chỉ: ~90–95%
