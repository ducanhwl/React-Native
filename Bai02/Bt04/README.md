# Link Expo
https://snack.expo.dev/@ducanh-cdcntt18b/multiscreenapp


# MultiScreenApp - Báo cáo component và thay đổi giao diện

##  Cấu trúc thư mục

```text
MultiScreenApp/
├── App.js
├── src/
│   ├── data/
│   │   └── items.js
│   ├── navigation/
│   │   └── RootNavigator.js
│   └── screens/
│       ├── HomeScreen.js
│       ├── ListScreen.js
│       ├── DetailScreen.js
│       └── ProfileScreen.js
├── package.json
└── README.md
```

##  Mô tả các component và dòng code thay đổi giao diện

###  `HomeScreen` - Trang chủ

**Mã nguồn quan sát được** (đã chuẩn hóa khoảng trắng):

```jsx
import React from 'react';
import { View, Text, TouchableOpacity, StyleSheet } from 'react-native';

export default function HomeScreen({ navigation }) {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>Chào mừng đến MultiScreenApp</Text>
      <Text style={styles.subtitle}>
        Ứng dụng minh họa Stack & Tab Navigation
      </Text>
      <TouchableOpacity
        style={styles.button}
        onPress={() => navigation.navigate('ListTab', { screen: 'List' })}
      >
        <Text style={styles.buttonText}>Xem danh sách</Text>
      </TouchableOpacity>
    </View>
  );
}
```

**Giải thích theo dòng/lệnh:**

| Lệnh | Tác dụng đối với giao diện |
|---|---|
| `<View style={styles.container}>` | Tạo khung chứa các thành phần trang chủ. |
| `<Text style={styles.title}>` | Hiển thị tiêu đề chào mừng. |
| `<Text style={styles.subtitle}>` | Hiển thị dòng mô tả về điều hướng. |
| `<TouchableOpacity ...>` | Tạo vùng có thể nhấn. |
| `onPress={() => navigation.navigate('ListTab', { screen: 'List' })}` | Khi nhấn, yêu cầu điều hướng tới màn hình `List` trong `ListTab`. |
| `styles.buttonText` | Áp dụng kiểu chữ cho nút. |

**Sự thay đổi giao diện:**
1. Trước khi nhấn: trang chủ có tiêu đề, mô tả và nút **Xem danh sách**.
2. Sau khi nhấn: ứng dụng điều hướng tới màn hình danh sách nếu cấu hình điều hướng khớp với tên route.

<img width="611" height="694" alt="{E64F51DD-5C5B-4094-A6A1-C2EF737B5860}" src="https://github.com/user-attachments/assets/6332ed38-4d7c-4c1d-aca9-357267c32e89" />

<img width="628" height="662" alt="{2FB6D4EF-C09D-47EA-9C82-BCEF658FA410}" src="https://github.com/user-attachments/assets/55c68788-8878-42e6-ba91-5e9e5df725a9" />



###  `RootNavigator` - Component điều hướng

Dự án có tệp `src/navigation/RootNavigator.js`. Trang chủ gọi route `ListTab` và màn hình con `List`.

**Ví dụ minh họa ý tưởng điều hướng, không phải code đã xác minh:**

```jsx
// Điều hướng tới tab danh sách và màn hình List
navigation.navigate('ListTab', { screen: 'List' });
```

<img width="584" height="53" alt="{A71C28DD-0A96-4BC2-9A17-9BC71F3BD66E}" src="https://github.com/user-attachments/assets/cdd5971a-7d3b-4bd3-b860-052579907893" />


<img width="613" height="49" alt="{40F99C3E-5BCC-4067-8498-D4932DE3D4E8}" src="https://github.com/user-attachments/assets/3923c483-bfdd-4d30-89c6-816a0ab5a794" />

###  `ListScreen` - Màn hình danh sách

Dự án có tệp `src/screens/ListScreen.js` và tệp dữ liệu `src/data/items.js`. Cần đối chiếu mã thật để xác nhận cách hiển thị từng mục.

**Ví dụ minh họa cách render danh sách (không phải code gốc):**

```jsx
<FlatList
  data={items}
  keyExtractor={(item) => String(item.id)}
  renderItem={({ item }) => (
    <TouchableOpacity onPress={() => navigation.navigate('Detail', { item })}>
      <Text>{item.title}</Text>
    </TouchableOpacity>
  )}
/>
```

**Sự thay đổi giao diện cần ghi nhận:**
- Trước: danh sách các mục.
- Sau khi chọn một mục: trang chi tiết tương ứng, nếu ứng dụng có cấu hình thao tác này.

<img width="592" height="650" alt="{7FAC04F4-DDAA-4DDE-A50E-4EE372E4DFBA}" src="https://github.com/user-attachments/assets/925c0016-14ca-4167-b8ce-635d3aaaeef8" />

###  `DetailScreen` - Màn hình chi tiết

Dự án có tệp `src/screens/DetailScreen.js`. Màn hình này cần được chụp và đối chiếu với cách nhận dữ liệu trong mã thực tế.

**Ví dụ minh họa nhận tham số (không phải code gốc):**

```jsx
function DetailScreen({ route }) {
  const item = route.params?.item;
  return <Text>{item?.title ?? 'Chưa có dữ liệu'}</Text>;
}
```


<img width="601" height="650" alt="{01ADC234-F9B4-439F-AE47-B42478AA0A35}" src="https://github.com/user-attachments/assets/bb17d74f-4d70-41eb-b73e-4f92012fdf25" />


### `ProfileScreen` - Màn hình hồ sơ

Dự án có tệp `src/screens/ProfileScreen.js`. Nội dung cụ thể chưa được xác minh từ trang đang mở.

**Ảnh cần chụp:** giao diện hồ sơ sau khi chuyển sang màn hình này.

<img width="583" height="655" alt="{AFDF2FFC-DF27-4BC2-AC44-C76FF2495155}" src="https://github.com/user-attachments/assets/91faead7-477b-4ec3-b4b3-96ae46edf0ad" />



###  `App.js` - Component gốc

`App.js` là tệp gốc của dự án. Cần trích đoạn mã thực tế từ tệp này để giải thích cách kết nối component điều hướng với ứng dụng.

**Ví dụ cấu trúc thường dùng (không phải code đã xác minh):**

```jsx
export default function App() {
  return <RootNavigator />;
}
```
