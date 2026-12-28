# Link Expo
https://snack.expo.dev/@ducanh-cdcntt18b/ungdungcanhan

#  Tủ Sách Online

> Ứng dụng quản lý tủ sách cá nhân xây dựng bằng **React Native + Expo**, chạy trên web (Expo Snack) và mobile (Expo Go).

---



##   Giới thiệu

**Tủ Sách Online** là ứng dụng CRUD đơn giản giúp người dùng:

-  Xem toàn bộ sách trong tủ dưới dạng lưới trực quan
-  Thêm sách mới với đầy đủ thông tin (tên, tác giả, thể loại, ảnh bìa, mô tả)
-  Chỉnh sửa thông tin sách đã có
-  Xoá sách khỏi tủ
-  Tìm kiếm theo tên/tác giả và lọc theo thể loại
-  Đánh dấu sách yêu thích
-  Tự động thích ứng mọi kích cỡ màn hình (điện thoại → tablet → desktop)

**Điểm nhấn thiết kế**: giao diện lấy cảm hứng từ **kệ sách thư viện thực tế** — mỗi cuốn sách hiển thị như một bìa sách thu nhỏ, sắp xếp thành lưới đều đặn, giữ nguyên tỉ lệ bìa 2:3 bất kể màn hình lớn nhỏ.

---

##   Ý tưởng thiết kế

###  Triết lý giao diện

| Nguyên tắc | Cách thể hiện |
|---|---|
| **Bìa sách là trung tâm** | Ảnh bìa chiếm ~75% diện tích thẻ, giữ tỉ lệ `aspectRatio: 2/3` chuẩn như sách thật |
| **Thông tin tối giản** | Chỉ hiển thị tên (2 dòng) + tác giả (1 dòng) + thể loại (1 dòng) trên thẻ |
| **Màu sắc trung tính** | Nền `#f5f5f5`, thẻ `#fff`, điểm nhấn `#007AFF` (xanh iOS) → mắt không mỏi khi duyệt nhiều sách |
| **Khoảng thở rộng rãi** | Padding 12px, gap 12px giữa các thẻ → cảm giác thoáng, dễ phân biệt từng cuốn |
| **Bóng đổ nhẹ** | `elevation: 2` tạo cảm giác thẻ nổi trên nền, không chìm vào background |

### 2.2. Ý tưởng responsive

Không dùng breakpoint cố định kiểu CSS — thay vào đó, **tính toán động** dựa trên chiều rộng thực tế của cửa sổ:

```
Số cột = clamp(2, round(width / 200), 6)
Chiều rộng thẻ = (width - padding*2 - gap*(cols-1)) / cols
```

Kết quả:

| Thiết bị | Chiều rộng | Số cột |
|---|---|---|
| iPhone SE | 375px | 2 |
| iPhone 14 Pro Max | 430px | 2 |
| iPad Mini | 768px | 4 |
| iPad Pro | 1024px | 5 |
| Desktop | 1280px | 6 |

Người dùng **xoay ngang** hoặc **kéo cửa sổ** → lưới tự sắp xếp lại ngay lập tức mà không cần reload.

### 2.3. Ý tưởng điều hướng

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

**Lý do chọn mô hình này**: Chi tiết sách và form không thuộc về riêng tab nào — chúng là "lớp phủ" lên trên toàn bộ app, nên đặt ở Stack ngoài cùng là hợp lý.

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

##  4. Chức năng từng component

### 4.1. `BooksContext.js` — Linh hồn dữ liệu

**Vai trò**: Cung cấp danh sách sách + các hàm thao tác cho toàn app.

| Hàm | Mô tả | Trả về |
|---|---|---|
| `addBook(data)` | Thêm sách mới vào **đầu** mảng, tự sinh `id = Date.now()` | Object sách mới |
| `updateBook(id, updates)` | Gộp thông tin mới vào sách có `id` tương ứng | — |
| `deleteBook(id)` | Loại sách khỏi mảng | — |

**Hook `useBooks()`**: Truy xuất nhanh context trong bất kỳ component nào. Throw lỗi nếu dùng ngoài `<BooksProvider>` → giúp bắt bug sớm.

**Tại sao dùng Context thay vì Redux?** App nhỏ, state đơn giản → Context đủ dùng, không cần boilerplate Redux. Nếu mở rộng sang auth, sync cloud → có thể nâng cấp sau.

---

### 4.2. `BookCard.js` — Thẻ sách thông minh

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

### 4.3. `useResponsive()` — Bộ não responsive

**Vai trò**: Một hook duy nhất trả về mọi thông số cần thiết để dựng giao diện thích ứng.

| Giá trị trả về | Ý nghĩa |
|---|---|
| `width`, `height` | Kích thước cửa sổ hiện tại |
| `isSmall`, `isTablet`, `isDesktop` | Cờ boolean phân loại thiết bị |
| `gridColumns` | Số cột cho lưới sách (2–6) |
| `cardWidth` | Chiều rộng chính xác cho mỗi thẻ |
| `padding`, `gap` | Hằng số khoảng cách dùng xuyên suốt |

**Cơ chế hoạt động**:

1. `useWindowDimensions()` của React Native **tự động re-render** component khi cửa sổ đổi kích thước.
2. Hook tính `gridColumns` và `cardWidth` mới.
3. Các màn hình dùng hook này tự render lại lưới với số cột mới.
4. `FlatList` có `key={`home-${gridColumns}`}` → buộc remount khi số cột đổi (vì `numColumns` không thể thay đổi động).

**Tại sao không dùng CSS media query?** React Native không có CSS → phải tính trong JS. Cách này còn mượt hơn vì áp dụng cho cả native lẫn web.

---

### 4.4. `HomeScreen.js` — Trang chủ

**Vai trò**: Cửa ngõ chính — hiển thị toàn bộ tủ sách.

| Thành phần | Chức năng |
|---|---|
| Header `➕` | Mở `AddEditBook` ở chế độ **thêm mới** (dùng `useLayoutEffect` để chèn vào navigation header) |
| Heading "📚 Tủ sách của bạn (N)" | Đếm số sách hiện có |
| `FlatList` grid | Render từng `BookCard`, nhấn vào → `BookDetail` |
| `ListEmptyComponent` | Thông báo khi chưa có sách nào |

**Điểm đáng chú ý**: Dùng `navigation.setOptions()` trong `useLayoutEffect` thay vì đặt trong `AppNavigator` → nút ➕ chỉ xuất hiện ở Home, không ảnh hưởng tab khác.

---

### 4.5. `SearchScreen.js` — Tìm kiếm & lọc

**Vai trò**: Tìm sách nhanh theo 2 tiêu chí kết hợp.

| Thành phần | Chức năng |
|---|---|
| `TextInput` | Tìm theo tên sách **hoặc** tác giả (không phân biệt hoa thường) |
| Hàng chip thể loại | Lọc theo category; "Tất cả" bỏ lọc; danh sách thể loại **tự sinh** từ dữ liệu |
| `FlatList` kết quả | Lọc bằng `useMemo` để tránh tính lại khi không cần thiết |

**Cơ chế kết hợp**: `matchQuery && matchCategory` → người dùng có thể vừa gõ chữ vừa chọn thể loại để thu hẹp kết quả.

---

### 4.6. `FavoritesScreen.js` — Sách yêu thích

**Vai trò**: Chỉ hiển thị những sách đã đánh dấu ❤️.

**Cơ chế đồng bộ**:

- `useFocusEffect` → mỗi lần người dùng **quay lại tab này**, đọc lại danh sách favorites từ storage → luôn hiển thị đúng dù vừa thêm/xoá ❤️ ở màn khác.
- Lọc `books.filter(b => favorites.includes(b.id))` → nếu sách bị xoá khỏi tủ, nó cũng biến mất khỏi tab yêu thích (không bị "mồ côi").

---

### 4.7. `BookDetailScreen.js` — Chi tiết & điểm điều khiển CRUD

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

### 4.8. `AddEditBookScreen.js` — Form thêm/sửa

**Vai trò**: Một màn hình **kiêm 2 chế độ** dựa vào `route.params.bookId`.

| Trường | Bắt buộc | Ghi chú |
|---|---|---|
| Tên sách | ✅ | Validate trước khi lưu |
| Tác giả | ✅ | Validate trước khi lưu |
| Thể loại | ❌ | Mặc định "Chưa phân loại" |
| Link ảnh bìa | ❌ | Mặc định ảnh placeholder; có **preview trực tiếp** khi nhập URL |
| Mô tả | ❌ | Mặc định "Chưa có mô tả." |

**Cơ chế**:

- `existing = books.find(b => b.id === bookId)` → nếu có → **sửa**, nếu không → **thêm**.
- Giá trị form khởi tạo từ `existing` → tự động prefill khi sửa.
- `navigation.setOptions` đổi tiêu đề "Thêm sách mới" ↔ "Sửa sách".
- Nút submit đổi nhãn "➕ Thêm sách" ↔ "💾 Cập nhật".

**Lợi ích**: Không lặp code form cho 2 màn hình → dễ bảo trì, validate tập trung 1 chỗ.

---

### 4.9. `AppNavigator.js` — Bản đồ điều hướng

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

### 4.10. `storage.js` — Yêu thích

**Vai trò**: Quản lý danh sách ID sách yêu thích.

| Hàm | Mô tả |
|---|---|
| `getFavorites()` | Trả về mảng ID yêu thích (Promise) |
| `toggleFavorite(id)` | Đảo trạng thái yêu thích của sách → trả về `true`/`false` mới |

**Tại sao trả Promise?** Để sau này thay bằng `AsyncStorage` (bất đồng bộ) mà **không cần sửa code** các màn hình gọi nó.

---

##  5. Luồng dữ liệu

```
┌─────────────────────────────────────────────────────────┐
│                     BooksProvider                       │
│  state: [books]  ← seed từ data/books.js                │
│  actions: addBook / updateBook / deleteBook             │
└────────────────────┬────────────────────────────────────┘
                     │ useBooks()
        ┌────────────┼────────────┬─────────────┐
        ▼            ▼            ▼             ▼
   HomeScreen  SearchScreen  Favorites  BookDetail
        │                                    │
        │ navigate(bookId)                   │ navigate(bookId)
        └──────────► BookDetail ◄────────────┘
                         │
                         │ navigate(bookId?)
                         ▼
                  AddEditBook
                         │
                         │ addBook() / updateBook()
                         ▼
                  BooksProvider (cập nhật state)
                         │
                         └──► Tất cả màn hình tự render lại
```

**Yêu thích** đi luồng riêng qua `storage.js`, không nằm trong BooksContext vì:

- Không ảnh hưởng đến dữ liệu sách (chỉ là metadata của người dùng).
- Sau này có thể đồng bộ theo user (đăng nhập) mà không đụng đến logic sách.

---

##  6. Responsive — Bảng tổng hợp#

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

---

##  7. Cách chạy

### Trên Expo Snack (nhanh nhất)

1. Mở [snack.expo.dev](https://snack.expo.dev) → tạo Snack mới.
2. Tạo cấu trúc thư mục như mục **3**.
3. Copy nội dung các file trong tài liệu này vào đúng vị trí.
4. Nhấn **Add dependency** và thêm:
   - `@react-navigation/native`
   - `@react-navigation/native-stack`
   - `@react-navigation/bottom-tabs`
   - `react-native-safe-area-context`
   - `react-native-screens`
5. Chạy tab **Web** để test nhanh → hoặc quét QR bằng **Expo Go**.

### Trên máy local

```bash
npx create-expo-app tu-sach-online
cd tu-sach-online
npx expo install @react-navigation/native @react-navigation/native-stack \
  @react-navigation/bottom-tabs react-native-safe-area-context \
  react-native-screens
# Copy các file vào, sau đó:
npx expo start
```

---

##  8. Checklist test

| Chức năng | Cách test | Kết quả mong đợi |
|---|---|---|
| Xem danh sách | Mở app | Lưới 2–6 cột tuỳ màn hình, 10 sách mẫu |
| Thêm | Home ➕ → điền form → Lưu | Sách mới xuất hiện **đầu danh sách**, số đếm tăng |
| Validate | Bỏ trống tên/tác giả → Lưu | Alert yêu cầu nhập đủ |
| Sửa | Detail ✏️ → đổi tên → Cập nhật | Tên đổi ở Detail **và** ở danh sách |
| Xoá | Detail 🗑️ → xác nhận | Quay về danh sách, sách biến mất |
| Tìm kiếm | Tab Search, gõ "harry" | Chỉ hiện Harry Potter |
| Lọc | Chọn thể loại "Khoa học" | Chỉ hiện sách khoa học |
| Kết hợp | Gõ "sapiens" + chọn "Lịch sử" | Vẫn hiện Sapiens |
| Yêu thích | Detail ❤️ | Icon đỏ, sách xuất hiện ở tab Favorites |
| Bỏ yêu thích | Detail ❤️ lần nữa | Sách biến mất khỏi tab Favorites |
| Responsive | Resize cửa sổ / xoay máy | Số cột tự đổi, thẻ co giãn mượt |
| Xoá sách yêu thích | Yêu thích → sang Detail → xoá | Sách biến mất khỏi cả Home lẫn Favorites |

---

