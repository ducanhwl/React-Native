# Link Expo
https://snack.expo.dev/@ducanh-cdcntt18b/myapp_v2

# MyApp_V2 - Giao diện Ứng dụng React Native


##  Cấu trúc dự án

```text
App.js
components/
  ProductCard.js
context/
  CartContext.js
data/
  products.js
navigation/
  RootNavigator.js
screens/
  HomeScreen.js
  ProductDetailScreen.js
  CartScreen.js
  ProfileScreen.js
app.json
package.json
README.md
```

##  Component gốc: App

Đây là phần mã nguồn quan sát được trong `App.js` (định dạng lại để dễ đọc):

```jsx
import React from 'react';
import { NavigationContainer } from '@react-navigation/native';
import { SafeAreaProvider } from 'react-native-safe-area-context';
import { StatusBar } from 'expo-status-bar';
import { CartProvider } from './context/CartContext';
import RootNavigator from './navigation/RootNavigator';

export default function App() {
  return (
    <SafeAreaProvider>
      <CartProvider>
        <NavigationContainer>
          <StatusBar style="dark" />
          <RootNavigator />
        </NavigationContainer>
      </CartProvider>
    </SafeAreaProvider>
  );
}
```

**Giải thích:**
- `SafeAreaProvider`: cung cấp ngữ cảnh vùng hiển thị an toàn.
- `CartProvider`: bao bọc cây component để chia sẻ trạng thái giỏ hàng.
- `NavigationContainer`: bao bọc hệ thống điều hướng.
- `StatusBar`: đặt kiểu hiển thị thanh trạng thái là `dark`.
- `RootNavigator`: component điều hướng gốc.



<img width="1899" height="1015" alt="{3F08E9F0-645C-4935-BA42-91C56E94FCA0}" src="https://github.com/user-attachments/assets/8becec08-147b-4040-8ac6-71d5541c33a2" />



##  Các component và thay đổi giao diện

###  `ProductCard` - Thẻ sản phẩm

**Vai trò dự kiến:** Hiển thị thông tin của một sản phẩm trên màn hình danh sách.

**Ví dụ code minh họa cách thay đổi giao diện theo thuộc tính:**

```jsx
function ProductCard({ product, selected, onPress }) {
  return (
    <TouchableOpacity
      onPress={onPress}
      style={{
        padding: 12,
        borderWidth: selected ? 2 : 1,
        borderColor: selected ? '#2563eb' : '#ddd',
        borderRadius: 12,
      }}
    >
      <Text>{product.name}</Text>
      <Text>{product.price}</Text>
    </TouchableOpacity>
  );
}
```

**Thay đổi minh họa:** Khi `selected` chuyển từ `false` sang `true`, viền thẻ đổi từ xám sang xanh và dày hơn. Đây là ví dụ về state/props, **chưa xác nhận dự án hiện tại có hiệu ứng này**.

| Trạng thái | Ảnh cần chụp |
|---|---|
| Trước khi chọn | <img width="949" height="487" alt="{1D3E6F04-FF7F-4791-B65C-F9509E124C8E}" src="https://github.com/user-attachments/assets/5aaff057-f153-467f-92a9-e508bb321c47" />
 |
| Sau khi chọn |<img width="957" height="548" alt="{B3D11C3D-56B4-43FA-8B32-2B0243999F15}" src="https://github.com/user-attachments/assets/f355c1ad-dcde-422c-9cd2-81fbd34521f7" />
|

### `HomeScreen` - Màn hình chính

**Vai trò dự kiến:** Chứa danh sách sản phẩm và sử dụng `ProductCard` để hiển thị từng mục.

**Ví dụ code:**

```jsx
<FlatList
  data={products}
  keyExtractor={(item) => String(item.id)}
  renderItem={({ item }) => (
    <ProductCard product={item} onPress={() => openProduct(item)} />
  )}
/>
```
<img width="1899" height="1048" alt="{5F81B7F2-E4C1-4C0E-967C-90FA09498641}" src="https://github.com/user-attachments/assets/7303f226-bb63-46f8-adbe-8da89534f1a2" />


###  `ProductDetailScreen` - Chi tiết sản phẩm

**Vai trò dự kiến:** Hiển thị thông tin chi tiết của sản phẩm được chọn.

**Ví dụ code:**

```jsx
<Button title="Thêm vào giỏ hàng" onPress={() => addToCart(product)} />
```
<img width="952" height="634" alt="{24AE6E22-B5D4-4172-AE23-4A212141BE6B}" src="https://github.com/user-attachments/assets/840a9cad-678a-4a9a-9641-1b2d5ae5de67" />


###  `CartContext` - Quản lý trạng thái giỏ hàng

Trong `App.js`, `CartProvider` bao bọc `RootNavigator`, vì vậy các màn hình nằm trong cây này có thể sử dụng context nếu được triển khai tương ứng.

**Ví dụ code minh họa:**

```jsx
const [cartItems, setCartItems] = useState([]);

function addToCart(product) {
  setCartItems((items) => [...items, product]);
}
```



###  `CartScreen` - Màn hình giỏ hàng

**Vai trò dự kiến:** Hiển thị các sản phẩm đã được thêm vào giỏ.

**Ví dụ code:**

```jsx
{cartItems.length === 0 ? (
  <Text>Giỏ hàng trống</Text>
) : (
  cartItems.map((item, index) => (
    <Text key={`${item.id}-${index}`}>{item.name}</Text>
  ))
)}
```

**Thay đổi minh họa:**
- Ban đầu: giỏ hàng trống.
- Sau khi thêm: xuất hiện sản phẩm trong danh sách.

<img width="971" height="690" alt="{E0E61885-1A59-4EBE-98D7-EBE4B0DAC3B7}" src="https://github.com/user-attachments/assets/9eef9495-906d-4245-80c9-7f48b3a73e1b" />

<img width="960" height="659" alt="{36FDA9C6-A310-4781-9286-C6A85EF6DF73}" src="https://github.com/user-attachments/assets/4f0135d8-113b-454d-b39f-c18e8ddbe710" />



###  `ProfileScreen` - Màn hình cá nhân

<img width="952" height="658" alt="{D93FB6C4-DE7C-461A-B606-C6B9AC3AD07E}" src="https://github.com/user-attachments/assets/37822127-3686-43b4-9d92-afd3d4957799" />


###  `RootNavigator` - Điều hướng

`RootNavigator` được gọi trong `NavigationContainer` tại `App.js`.

```jsx
<Stack.Navigator>
  <Stack.Screen name="Home" component={HomeScreen} />
  <Stack.Screen name="ProductDetail" component={ProductDetailScreen} />
  <Stack.Screen name="Cart" component={CartScreen} />
  <Stack.Screen name="Profile" component={ProfileScreen} />
</Stack.Navigator>
```

**Thay đổi cần ghi nhận:** Ảnh trước và sau khi chuyển màn hình, ví dụ từ trang chủ sang chi tiết sản phẩm.

