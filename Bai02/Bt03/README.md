# ProductApp - Ứng dụng quản lý sản phẩm

##  Các component và giao diện

###  ProductCard: thẻ sản phẩm

Phần code quan sát được trong `ProductCard.js` (trích đoạn, định dạng lại):

```jsx
<View style={styles.card}>
  <Image source={{ uri: image }} style={styles.image} resizeMode="cover" />
  <View style={styles.info}>
    <Text style={styles.name} numberOfLines={2}>{name}</Text>
    <Text style={styles.price}>{price}</Text>
    <Text style={styles.desc} numberOfLines={2}>{description}</Text>
    <View style={styles.actions}>
      {/* Các nút thao tác nằm tại đây */}
    </View>
  </View>
</View>
```

**Giải thích:**
- `Image`: hiển thị ảnh sản phẩm từ địa chỉ `uri`.
- `name`, `price`, `description`: hiển thị thông tin sản phẩm.
- `numberOfLines={2}`: giới hạn tên và mô tả ở hai dòng.
- `styles.actions`: vùng chứa các thao tác; component có nhận `onEdit` và `onDelete` theo phần mã quan sát được.

<img width="795" height="529" alt="{510E750D-3F49-4193-814E-D03C1E85FB0C}" src="https://github.com/user-attachments/assets/f42d9988-e642-4854-b0bc-2e78380147d0" />




###  ProductForm: biểu mẫu sản phẩm

Dự án có tệp `ProductForm.js`. Có thể dùng phần này trong báo cáo để trình bày giao diện nhập và chỉnh sửa dữ liệu, sau khi đối chiếu mã nguồn thực tế.

**Ví dụ về thay đổi nội dung ô nhập:**

```jsx
const [name, setName] = useState('');

<TextInput
  value={name}
  onChangeText={setName}
  placeholder="Tên sản phẩm"
/>
```

- **Trước:** ô nhập chưa có nội dung.
- **Sau:** văn bản vừa nhập xuất hiện trong ô.

<img width="787" height="218" alt="{B693A06D-9764-4658-B9EC-54DE64961466}" src="https://github.com/user-attachments/assets/3c36cf2c-976e-4b31-9b0a-34c246a6aff8" />


<img width="779" height="559" alt="{8B6773DA-D28F-4B83-8D4A-0D0DDDD880A7}" src="https://github.com/user-attachments/assets/7f2e5775-be03-4a03-be81-f0b8ba6bf861" />



###  App: component gốc

`App.js` là điểm vào của ứng dụng. Khi hoàn thiện README, bổ sung đoạn code từ tệp này thể hiện cách kết hợp `ProductCard`, `ProductForm` và trạng thái danh sách sản phẩm.

**Ví dụ về cập nhật danh sách (không phải mã gốc):**

```jsx
const [products, setProducts] = useState(initialProducts);

function removeProduct(id) {
  setProducts(current => current.filter(item => item.id !== id));
}
```

**Thay đổi giao diện minh họa:** khi xóa một sản phẩm, thẻ tương ứng biến mất khỏi danh sách.

<img width="1531" height="904" alt="{7814D711-6C22-4D00-B132-36EACDA60274}" src="https://github.com/user-attachments/assets/0dc8bd35-deaa-47e5-a4b5-daf626991d5e" />


<img width="1649" height="903" alt="{19BF45AE-1F10-4622-A20D-F43855B0581F}" src="https://github.com/user-attachments/assets/9c09f051-bd6f-43e1-8a0d-45fc767fdd8c" />



###  data/products.js: dữ liệu sản phẩm

Tệp `data/products.js` dùng để tổ chức dữ liệu sản phẩm. Khi báo cáo, trích một phần dữ liệu thực tế và đối chiếu với nội dung được hiển thị trên `ProductCard`.

##  Bảng theo dõi thay đổi giao diện

| Component | Thao tác kiểm tra | Ảnh trước | Ảnh sau |
|---|---|---|---|
| ProductCard | Hiển thị sản phẩm | `images/product-card.png` | Chụp sau thay đổi dữ liệu |
| ProductForm | Nhập thông tin | `images/form-before.png` | `images/form-after.png` |
| App / danh sách | Xóa sản phẩm (nếu có) | `images/list-before-delete.png` | `images/list-after-delete.png` |
| App / danh sách | Thêm hoặc sửa sản phẩm (nếu có) | Chụp trước thao tác | Chụp sau thao tác |

##  Cách hoàn thiện hình ảnh

1. Mở ứng dụng tại liên kết Expo Snack phía trên.
2. Chụp ảnh từng giao diện và trạng thái trước/sau khi thao tác.
3. Tạo thư mục `images/` bên cạnh `README.md`.
4. Đặt tên ảnh theo các đường dẫn trong README.
5. Thay các ví dụ code bằng trích đoạn mã thực tế, nhất là `ProductForm.js` và `App.js`.
