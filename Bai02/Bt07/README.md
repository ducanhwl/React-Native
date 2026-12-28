# Link Expo
https://snack.expo.dev/@ducanh-cdcntt18b/bookingapp

# BookingApp - Báo cáo component và thay đổi giao diện

## 2. Cấu trúc dự án

```text
BookingApp/
├── App.js
├── src/
│   ├── components/
│   ├── context/
│   │   └── AppointmentContext.js
│   ├── data/
│   └── screens/
│       ├── HomeScreen.js
│       ├── ServiceDetailScreen.js
│       ├── BookingScreen.js
│       ├── ConfirmationScreen.js
│       └── AppointmentsScreen.js
├── package.json
└── README.md
```

##  Phân tích `App.js` và điều hướng



```jsx
import React from 'react';
import { Pressable, Text, StyleSheet } from 'react-native';
import { NavigationContainer } from '@react-navigation/native';
import { createNativeStackNavigator } from '@react-navigation/native-stack';
import { AppointmentProvider } from './src/context/AppointmentContext';
import HomeScreen from './src/screens/HomeScreen';
import ServiceDetailScreen from './src/screens/ServiceDetailScreen';
import BookingScreen from './src/screens/BookingScreen';
import ConfirmationScreen from './src/screens/ConfirmationScreen';
import AppointmentsScreen from './src/screens/AppointmentsScreen';
```

### Giải thích các dòng code

| Code | Vai trò |
|---|---|
| `Pressable` | Thành phần có thể nhận thao tác nhấn. |
| `Text` | Hiển thị văn bản. |
| `StyleSheet` | Khai báo kiểu giao diện. |
| `NavigationContainer` | Thành phần bao bọc hệ thống điều hướng. |
| `createNativeStackNavigator` | Tạo bộ điều hướng kiểu Stack. |
| `AppointmentProvider` | Provider được import từ context lịch hẹn. |
| Các import `*Screen` | Nạp những màn hình tương ứng. |

**Ví dụ cách đăng ký màn hình, không phải code đã xác minh:**

```jsx
const Stack = createNativeStackNavigator();

<NavigationContainer>
  <AppointmentProvider>
    <Stack.Navigator>
      <Stack.Screen name="Home" component={HomeScreen} />
      <Stack.Screen name="ServiceDetail" component={ServiceDetailScreen} />
      <Stack.Screen name="Booking" component={BookingScreen} />
      <Stack.Screen name="Confirmation" component={ConfirmationScreen} />
      <Stack.Screen name="Appointments" component={AppointmentsScreen} />
    </Stack.Navigator>
  </AppointmentProvider>
</NavigationContainer>
```

Tên route và vị trí `AppointmentProvider` trong ví dụ cần được đối chiếu với `App.js` thực tế.

##  Các màn hình và thay đổi giao diện

###  `HomeScreen` - Trang chủ

**Vai trò dự kiến:** Điểm bắt đầu để xem các dịch vụ.

**Ví dụ minh họa:**

```jsx
<Pressable onPress={() => navigation.navigate('ServiceDetail', { service })}>
  <Text>{service.name}</Text>
</Pressable>
```


<img width="1900" height="872" alt="{BFDC2121-B3AE-4D6A-9989-EE20C6E4230D}" src="https://github.com/user-attachments/assets/f70b2167-d35c-4bf4-a1f7-57842382e931" />
 
###  `ServiceDetailScreen` - Chi tiết dịch vụ

**Vai trò dự kiến:** Trình bày thông tin dịch vụ và cung cấp thao tác tiếp tục đặt lịch.

**Trước:** thông tin dịch vụ. **Sau:** biểu mẫu đặt lịch nếu người dùng nhấn nút và route phù hợp.

<img width="703" height="528" alt="{3C6BD424-56A0-4E57-8944-CE4B259D0509}" src="https://github.com/user-attachments/assets/8a35954e-c443-454e-9a90-96c3bd82a549" />


###  `BookingScreen` - Đặt lịch

**Vai trò dự kiến:** Nhập thông tin đặt lịch. Các trường thực tế cần được xác minh từ mã nguồn.


**Trước:** biểu mẫu chưa nhập. **Sau:** các ô hiển thị dữ liệu đã nhập.

<img width="1890" height="824" alt="{2DE039E5-2E49-4B2B-8542-22059E0E9D53}" src="https://github.com/user-attachments/assets/91435264-385d-4444-a2ec-a582d6af448c" />


<img width="1914" height="857" alt="{CB6EE53D-F582-468E-9143-0647E424AC68}" src="https://github.com/user-attachments/assets/ae91828c-2a46-4c64-9d7f-44f2debd8a2a" />



###  `ConfirmationScreen` - Xác nhận

**Vai trò dự kiến:** Hiển thị kết quả hoặc thông tin xác nhận lịch hẹn.

**Thay đổi cần ghi nhận:** giao diện trước khi hoàn tất đặt lịch và màn hình xác nhận sau khi thao tác thành công.

<img width="688" height="639" alt="{841B9581-5B1C-4259-BDE1-A4B441F6B520}" src="https://github.com/user-attachments/assets/1687e5f9-2c52-4de8-84bf-1a8536407eb5" />



### `AppointmentsScreen` - Danh sách lịch hẹn

**Vai trò dự kiến:** Hiển thị các lịch hẹn được quản lý trong ứng dụng.

<img width="701" height="382" alt="{6EBE95F1-9CA0-47F9-8DBB-E6DB1EC2A291}" src="https://github.com/user-attachments/assets/acf1f4ab-5d10-4579-bd07-82c2a269a7ce" />

###  `AppointmentContext` - Quản lý dữ liệu lịch hẹn

Dự án import `AppointmentProvider` từ `src/context/AppointmentContext`. Context có thể được dùng để chia sẻ dữ liệu lịch hẹn giữa các màn hình
