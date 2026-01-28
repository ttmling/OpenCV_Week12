'''
hand_gesture_mouse/
│
├── 📁 src/
│   ├── main.py                  # File chạy chính
│   │
│   ├── 📁 capture/               # Mở camera & MediaPipe
│   │   ├── camera.py
│   │   └── hand_initializer.py
│   │
│   ├── 📁 movement/              # Di chuyển & smoothing
│   │   ├── screen_mapper.py
│   │   └── smoothing.py
│   │
│   ├── 📁 click/                 # Click trái / phải / double
│   │   ├── distance_calc.py
│   │   └── click_logic.py
│   │
│   ├── 📁 drag_scroll/           # Drag, drop, scroll
│   │   ├── drag_logic.py
│   │   └── scroll_logic.py
│   │
│   ├── 📁 state/                 # Quản lý trạng thái
│   │   └── state_machine.py
│   │
│   └── 📁 utils/
│       └── config.py             # Tham số, threshold, EMA
│
├── requirements.txt              # Danh sách thư viện
├── README.md                     # Mô tả hệ thống
└── .gitignore

'''
