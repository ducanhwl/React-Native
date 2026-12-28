# Link Expo
https://snack.expo.dev/@ducanh-cdcntt18b/animateapp

# AnimateApp - Báo cáo ứng dụng React Native

##  Cấu trúc thư mục

```text
AnimateApp/
├── App.js
├── components/
│   ├── ProgressCard.js
│   ├── ActionButton.js
│   └── AnimatedMessage.js
├── package.json
└── README.md
```

##  Phân tích `App.js`

###  Mã nguồn đã quan sát

```jsx
import React, { useState } from 'react';
import { View, StyleSheet, SafeAreaView } from 'react-native';
import ProgressCard from './components/ProgressCard';
import ActionButton from './components/ActionButton';
import AnimatedMessage from './components/AnimatedMessage';

export default function App() {
  const [progress, setProgress] = useState(0);
  const [completed, setCompleted] = useState(false);

  const handleStart = () => {
    if (completed) return;
    // Mỗi lần nhấn tăng 25% tiến độ
    const nextProgress = Math.min(progress + 0.25, 1);
    // Phần code tiếp theo chưa quan sát được.
  };
}
```


### Giải thích các dòng code

| Code | Giải thích |
|---|---|
| `useState(0)` | Khởi tạo tiến độ bằng 0. |
| `useState(false)` | Đánh dấu trạng thái chưa hoàn thành. |
| `if (completed) return` | Dừng xử lý nếu đã hoàn thành. |
| `Math.min(progress + 0.25, 1)` | Tính mức tăng 25% và không vượt 100%. |
| `ProgressCard` | Component được import để trình bày tiến độ. |
| `ActionButton` | Component được import cho thao tác. |
| `AnimatedMessage` | Component được import cho phần thông báo. |

Nếu `nextProgress` được cập nhật vào state sau mỗi lần nhấn, giá trị tiến độ lần lượt có thể là **0%, 25%, 50%, 75%, 100%**. Đoạn mã quan sát chưa xác minh bước cập nhật state và điều kiện hoàn thành.

## 4. Các component và thay đổi giao diện

### 4.1. `ProgressCard` - Thẻ tiến độ


**Trước:** tiến độ ở mức ban đầu. **Sau:** phần thanh tiến độ tăng khi giá trị `progress` tăng.

<img width="720" height="434" alt="{86485EF7-3313-48A0-B9C2-6F16E547FE2E}" src="https://github.com/user-attachments/assets/98d481b3-1710-47cb-89a4-ddb820382216" />


<img width="734" height="319" alt="{D35B8E48-27AA-4EB3-9BA0-6D0C134763B9}" src="https://github.com/user-attachments/assets/c8793ce2-8539-43c9-b94f-59bc1982808f" />



###  `ActionButton` - Nút thao tác

Nút thao tác để tăng tiến trình của thanh 

<img width="322" height="97" alt="{B046327F-79EE-4211-8E58-E6D9279109C1}" src="https://github.com/user-attachments/assets/5004915b-1793-4293-9290-5d78a29c840f" />

###  `AnimatedMessage` - Thông báo

**Mục đích dự kiến:** Hiển thị thông báo phản hồi theo trạng thái. Hiệu ứng động cụ thể chưa được xác minh.


**Trước:** thông báo đang thực hiện. **Sau:** thông báo hoàn thành, nếu component thực tế dùng trạng thái này.


<img width="732" height="371" alt="{5FC50AF0-1C4F-4FF3-9BAB-3C7FF6B02AB3}" src="https://github.com/user-attachments/assets/5e4b6c42-6c8e-4768-a2f2-44f604ea3769" />

Thông báo sau khi hoàn thành

##  Bảng so sánh thay đổi giao diện

| Thành phần | Trạng thái ban đầu | Trạng thái sau thao tác |
|---|---|---|
| `App` | `progress = 0`, `completed = false` | Tính `nextProgress` tăng 0,25, giới hạn 1 |
| `ProgressCard` | Tiến độ thấp | Tiến độ cao hơn (minh họa) |
| `ActionButton` | Có thể nhấn | Có thể vô hiệu hóa khi hoàn thành (minh họa) |
| `AnimatedMessage` | Thông báo ban đầu | Thông báo hoàn thành (minh họa) |
