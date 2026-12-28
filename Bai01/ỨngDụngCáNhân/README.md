# Link Expo
https://snack.expo.dev/@ducanh-cdcntt18b/ungdungcanhan

#  Tủ Sách Online

> Ứng dụng quản lý tủ sách cá nhân xây dựng bằng **React Native + Expo**, chạy trên web (Expo Snack) và mobile (Expo Go).

---
<img width="1905" height="1020" alt="{D26C7CA8-9500-4AEA-AB1E-CA0EC2CA37C3}" src="https://github.com/user-attachments/assets/9b80dc98-186e-472c-bf20-6b091a304fc6" />



##   Giới thiệu

**Tủ Sách Online** là ứng dụng CRUD đơn giản giúp người dùng:

-  Xem toàn bộ sách trong tủ dưới dạng lưới trực quan
-  Thêm sách mới với đầy đủ thông tin (tên, tác giả, thể loại, ảnh bìa, mô tả)
-  Chỉnh sửa thông tin sách đã có
-  Xoá sách khỏi tủ
-  Tìm kiếm theo tên/tác giả và lọc theo thể loại
-  Đánh dấu sách yêu thích
-  Tự động thích ứng mọi kích cỡ màn hình (điện thoại → tablet → desktop)


---


### Ý tưởng điều hướng

Mô hình **2 tầng**:

```
Stack Navigator (toàn app)
├── Main (Bottom Tabs — 3 tab chính)
│   ├── Home      → Danh sách sách
│   ├── Search    → Tìm kiếm & lọc
│   └── Favorites → Sách yêu thích
├── BookDetail    → Chi tiết 1 cuốn (mở từ bất kỳ tab nào)
└── AddEditBook   → Form thêm/sửa (mở từ Home  hoặc Detail )
```

###  Ý tưởng quản lý state

- **Danh sách sách** → `BooksContext` (global). Khi thêm/sửa/xoá, tất cả màn hình tự đồng bộ mà không cần truyền props nhiều tầng.
- **Danh sách yêu thích** → `utils/storage.js` (module-level biến, dễ thay bằng AsyncStorage sau này).
- **State cục bộ** (query tìm kiếm, category đang chọn, giá trị form) → `useState` trong từng screen.

###  Ý tưởng CRUD

- **Thêm**: Form trống → `addBook()` → thêm vào đầu mảng (sách mới hiện trên cùng).
- **Sửa**: Form được **prefill** từ sách đang chọn → `updateBook()` → thay thế object trong mảng.
- **Xoá**: Xác nhận 2 bước (`Alert` trên mobile, `confirm()` trên web) → `deleteBook()` → quay về danh sách.
- **Điểm mấu chốt**: `BookDetailScreen` nhận `bookId` (string) thay vì cả object → khi sửa, chi tiết cập nhật tên mới **ngay lập tức** mà không cần điều hướng lại.

---

### Kiến trúc thư mục

```
├── App.js                       # Entry — bọc BooksProvider + AppNavigator
├── context/
│   └── BooksContext.js          # Nguồn dữ liệu sách toàn cục + CRUD actions
├── data/
│   └── books.js                 # 10 cuốn sách mẫu (seed data)
├── utils/
│   ├── responsive.js            # Hook useResponsive() tính grid & kích thước thẻ
│   └── storage.js               # Quản lý danh sách sách yêu thích
├── components/
│   └── BookCard.js              # Thẻ sách tái sử dụng trong lưới
├── navigation/
│   └── AppNavigator.js          # Stack + Bottom Tabs
└── screens/
    ├── HomeScreen.js            # Danh sách toàn bộ sách
    ├── SearchScreen.js          # Tìm kiếm + lọc thể loại
    ├── FavoritesScreen.js       # Sách đánh dấu 
    ├── BookDetailScreen.js      # Chi tiết + nút sửa/xoá
    └── AddEditBookScreen.js     # Form thêm/sửa
```

---

##   Chức năng từng component

###  `BooksContext.js` — Linh hồn dữ liệu

**Vai trò**: Cung cấp danh sách sách + các hàm thao tác cho toàn app.

| Hàm | Mô tả | Trả về |
|---|---|---|
| `addBook(data)` | Thêm sách mới vào **đầu** mảng, tự sinh `id = Date.now()` | Object sách mới |
| `updateBook(id, updates)` | Gộp thông tin mới vào sách có `id` tương ứng | — |
| `deleteBook(id)` | Loại sách khỏi mảng | — |

**Hook `useBooks()`**: Truy xuất nhanh context trong bất kỳ component nào. Throw lỗi nếu dùng ngoài `<BooksProvider>` → giúp bắt bug sớm.

**Tại sao dùng Context thay vì Redux?** App nhỏ, state đơn giản → Context đủ dùng, không cần boilerplate Redux. Nếu mở rộng sang auth, sync cloud → có thể nâng cấp sau.

---

###  `BookCard.js` — Thẻ sách thông minh

**Vai trò**: Hiển thị một cuốn sách dưới dạng thẻ bấm được.

| Prop | Kiểu | Ý nghĩa |
|---|---|---|
| `book` | Object | Dữ liệu sách (title, author, category, cover) |
| `width` | Number | Chiều rộng thẻ do **cha truyền vào** (tính từ `useResponsive`) |
| `onPress` | Function | Callback khi nhấn vào thẻ |

**Đặc điểm thiết kế**:

- **Chiều rộng nhận từ ngoài** → thẻ không tự quyết định kích thước, mà để grid cha điều phối → đảm bảo các thẻ luôn vừa khít, không có item nào dư/thiếu trong hàng cuối.
- **`aspectRatio: 2/3`** cho ảnh → dù thẻ rộng 100px hay 300px, bìa vẫn giữ tỉ lệ chuẩn sách → không bao giờ bị méo.
- **`minHeight: 34`** trên title → tất cả thẻ có chiều cao bằng nhau kể cả khi tên ngắn/dài → hàng lưới luôn thẳng.
- **`numberOfLines`** trên cả 3 dòng text → không bao giờ tràn chữ, làm vỡ bố cục.

---

###  `useResponsive()` — Bộ não responsive

**Vai trò**: Một hook duy nhất trả về mọi thông số cần thiết để dựng giao diện thích ứng.

| Giá trị trả về | Ý nghĩa |
|---|---|
| `width`, `height` | Kích thước cửa sổ hiện tại |
| `isSmall`, `isTablet`, `isDesktop` | Cờ boolean phân loại thiết bị |
| `gridColumns` | Số cột cho lưới sách (2–6) |
| `cardWidth` | Chiều rộng chính xác cho mỗi thẻ |
| `padding`, `gap` | Hằng số khoảng cách dùng xuyên suốt |


1. `useWindowDimensions()` của React Native **tự động re-render** component khi cửa sổ đổi kích thước.
2. Hook tính `gridColumns` và `cardWidth` mới.
3. Các màn hình dùng hook này tự render lại lưới với số cột mới.
4. `FlatList` có `key={`home-${gridColumns}`}` → buộc remount khi số cột đổi (vì `numColumns` không thể thay đổi động).

---
 
###  `HomeScreen.js` — Trang chủ

**Vai trò**: Cửa ngõ chính — hiển thị toàn bộ tủ sách.

| Thành phần | Chức năng |
|---|---|
| Header `➕` | Mở `AddEditBook` ở chế độ **thêm mới** (dùng `useLayoutEffect` để chèn vào navigation header) |
| Heading " Tủ sách của bạn (N)" | Đếm số sách hiện có |
| `FlatList` grid | Render từng `BookCard`, nhấn vào → `BookDetail` |
| `ListEmptyComponent` | Thông báo khi chưa có sách nào |

---

###  `SearchScreen.js` — Tìm kiếm & lọc

**Vai trò**: Tìm sách nhanh theo 2 tiêu chí kết hợp.

| Thành phần | Chức năng |
|---|---|
| `TextInput` | Tìm theo tên sách **hoặc** tác giả (không phân biệt hoa thường) |
| Hàng chip thể loại | Lọc theo category; "Tất cả" bỏ lọc; danh sách thể loại **tự sinh** từ dữ liệu |
| `FlatList` kết quả | Lọc bằng `useMemo` để tránh tính lại khi không cần thiết |

**Cơ chế kết hợp**: `matchQuery && matchCategory` → người dùng có thể vừa gõ chữ vừa chọn thể loại để thu hẹp kết quả.

---

###  `FavoritesScreen.js` — Sách yêu thích

**Vai trò**: Chỉ hiển thị những sách đã đánh dấu ❤️.

**Cơ chế đồng bộ**:

- `useFocusEffect` → mỗi lần người dùng **quay lại tab này**, đọc lại danh sách favorites từ storage → luôn hiển thị đúng dù vừa thêm/xoá ❤️ ở màn khác.
- Lọc `books.filter(b => favorites.includes(b.id))` → nếu sách bị xoá khỏi tủ, nó cũng biến mất khỏi tab yêu thích (không bị "mồ côi").

---

###  `BookDetailScreen.js` — Chi tiết & điểm điều khiển CRUD

**Vai trò**: Hiển thị đầy đủ thông tin 1 cuốn + là **trung tâm điều khiển** (sửa/xoá/yêu thích).



| Thành phần | Chức năng |
|---|---|
| Ảnh bìa lớn | `width: '60%'`, `maxWidth: 260`, giữ tỉ lệ 2:3 |
| Nút ❤️ cạnh tên | Toggle yêu thích (đồng bộ với `storage`) |
| Header `✏️` | Mở `AddEditBook` với `bookId` → chế độ sửa |
| Header `🗑️` | Xác nhận 2 bước → xoá → `goBack()` |
| Nội dung | Tác giả, thể loại, mô tả |

**Xử lý đa nền tảng**:

```javascript
if (Platform.OS === 'web') window.confirm(...)
else Alert.alert(...)
```

Vì `Alert.alert` không hoạt động trên web, cần rẽ nhánh để UX mượt trên cả 2 nền tảng.

**Xử lý "sách bị xoá từ nơi khác"**: Nếu `book` không tìm thấy (do vừa bị xoá) → hiển thị thông báo "📕 Sách này không tồn tại" thay vì crash.

---

###  `AddEditBookScreen.js` — Form thêm/sửa

<img width="1061" height="897" alt="{C721081E-EE0F-4E8D-B4D9-3EE5775034C3}" src="https://github.com/user-attachments/assets/f03f6fa7-2a05-4ce2-9f1c-7e21af19556e" />


**Vai trò**: Một màn hình **kiêm 2 chế độ** dựa vào `route.params.bookId`.

| Trường | Bắt buộc | Ghi chú |
|---|---|---|
| Tên sách | ✅ | Validate trước khi lưu |
| Tác giả | ✅ | Validate trước khi lưu |
| Thể loại | ❌ | Mặc định "Chưa phân loại" |
| Link ảnh bìa | ❌ | Mặc định ảnh placeholder; có **preview trực tiếp** khi nhập URL |
| Mô tả | ❌ | Mặc định "Chưa có mô tả." |


- `existing = books.find(b => b.id === bookId)` → nếu có → **sửa**, nếu không → **thêm**.
- Giá trị form khởi tạo từ `existing` → tự động prefill khi sửa.
- `navigation.setOptions` đổi tiêu đề "Thêm sách mới" ↔ "Sửa sách".
- Nút submit đổi nhãn "➕ Thêm sách" ↔ "💾 Cập nhật".


---

###  `AppNavigator.js` — Bản đồ điều hướng

**Vai trò**: Định nghĩa toàn bộ cấu trúc màn hình.

**Bottom Tabs** (3 tab):

| Tab | Icon | Màn hình |
|---|---|---|
| Trang chủ | `home` / `home-outline` | HomeScreen |
| Tìm kiếm | `search` / `search-outline` | SearchScreen |
| Yêu thích | `heart` / `heart-outline` | FavoritesScreen |

Icon đổi theo `focused` → phản hồi thị giác rõ ràng.

**Stack** (3 route):

| Route | Màn hình | Xuất hiện từ |
|---|---|---|
| `Main` | MainTabs | Entry point (`headerShown: false` vì đã có tab bar) |
| `BookDetail` | BookDetailScreen | Home/Search/Favorites |
| `AddEditBook` | AddEditBookScreen | Home ➕ hoặc Detail ✏️ |

---

###  `storage.js` — Yêu thích

**Vai trò**: Quản lý danh sách ID sách yêu thích.

| Hàm | Mô tả |
|---|---|
| `getFavorites()` | Trả về mảng ID yêu thích (Promise) |
| `toggleFavorite(id)` | Đảo trạng thái yêu thích của sách → trả về `true`/`false` mới |


**Yêu thích** đi luồng riêng qua `storage.js`, không nằm trong BooksContext vì:

- Không ảnh hưởng đến dữ liệu sách (chỉ là metadata của người dùng).
- Sau này có thể đồng bộ theo user (đăng nhập) mà không đụng đến logic sách.

---

##  Responsive — Bảng tổng hợp#

<img width="515" height="670" alt="{BE43143A-0E9C-4EE4-B20E-3BDB3D5D20C1}" src="https://github.com/user-attachments/assets/c0262e43-a498-4346-a94a-a32f74c2a21b" />

| Kỹ thuật | Nơi áp dụng | Tác dụng |
|---|---|---|
| `useWindowDimensions` | `useResponsive` hook | Cập nhật realtime khi đổi kích thước |
| `aspectRatio: 2/3` | BookCard, Detail cover | Ảnh luôn đúng tỉ lệ |
| `numColumns={gridColumns}` | 3 màn hình grid | Số cột co giãn |
| `key={`...-${gridColumns}`}` | FlatList | Remount khi đổi số cột |
| `columnWrapperStyle={{ gap }}` | FlatList | Khoảng cách ngang |
| `maxWidth` + `alignSelf: 'center'` | Form, Detail | Nội dung không bị kéo quá rộng trên desktop |
| `width={cardWidth}` | BookCard | Thẻ luôn vừa khít mọi hàng |
| `numberOfLines` | BookCard | Không tràn chữ, không vỡ layout |
