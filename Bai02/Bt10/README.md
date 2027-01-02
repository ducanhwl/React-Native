## Link Expo

https://snack.expo.dev/@ducanh-cdcntt18b/bai02bt10shoppingapp


# ShoppingApp

Ứng dụng giỏ hàng mini bán linh kiện di động (React Native, Redux Toolkit, React Navigation).



## Component

### ProductCard
File: `src/components/ProductCard.js`

```js
dispatch(add(product))
```
Bấm "Thêm vào giỏ": số trên biểu tượng giỏ tăng.

| Trước | Sau |
|---|---|
|<img width="882" height="714" alt="{D7518FDA-4B5E-419B-BE42-C397836448DE}" src="https://github.com/user-attachments/assets/c62a5d0f-4acc-4374-baf9-296b1e851529" />|<img width="907" height="736" alt="{0C25420E-B627-448B-BE5D-39C64E93276D}" src="https://github.com/user-attachments/assets/143c7082-862d-4b03-b8a6-895ed7aed8d6" />|


### ProductDetail
File: `src/components/ProductDetail.js`

```js
const { product } = route.params;
```
Bấm vào sản phẩm: mở màn hình chi tiết.

| Trước | Sau |
|---|---|
|<img width="598" height="685" alt="image" src="https://github.com/user-attachments/assets/d4c55c24-28ef-4d19-9edc-49cafcae6f84" />|<img width="618" height="571" alt="image" src="https://github.com/user-attachments/assets/83985264-ff12-42b9-b4a3-d580599f21bb" />|

### CartItem
File: `src/components/CartItem.js`

```js
dispatch(increase(item.id))
dispatch(decrease(item.id))
dispatch(remove(item.id))
```
Tăng, giảm, xóa sản phẩm.

| Trước | Sau |
|---|---|
|<img width="611" height="788" alt="image" src="https://github.com/user-attachments/assets/4da0f7d0-6412-4dcd-9d9e-b27d65f3b1d4" />|<img width="619" height="809" alt="image" src="https://github.com/user-attachments/assets/88af935c-0bc2-4d7d-ab4e-8b5826ce4a43" />|

### CartBadge
File: `src/components/CartBadge.js`

```js
const count = useSelector(selectCount);
```
Số lượng hiển thị trên biểu tượng giỏ.

| Trước | Sau |
|---|---|
| ![](images/CartBadge-truoc.png) | ![](images/CartBadge-sau.png) |

### CartSummary
File: `src/components/CartSummary.js`

```js
const total = useSelector(selectTotal);
```
Tổng số lượng, tổng tiền tự cập nhật.

| Trước | Sau |
|---|---|
| ![](images/CartSummary-truoc.png) | ![](images/CartSummary-sau.png) |

### Checkout
File: `src/screens/index.js`

```js
dispatch(clear())
```
Hiện thông báo đặt hàng thành công.

| Trước | Sau |
|---|---|
| ![](images/Checkout-truoc.png) | ![](images/Checkout-sau.png) |

### ProductForm (thêm, sửa, xóa sản phẩm)
File: `src/components/ProductForm.js`, `src/store.js`, `src/components/ProductCard.js`

```js
dispatch(addProduct(item))
dispatch(updateProduct(item))
dispatch(deleteProduct(product.id))
```
Sửa hoặc xóa sản phẩm thì giỏ hàng cập nhật theo.

| Trước | Sau |
|---|---|
| ![](images/ProductForm-truoc.png) | ![](images/ProductForm-sau.png) |

## Nguồn ảnh
Wikimedia Commons, bộ ảnh Samsung SGH-D900i, © Raimond Spekking, CC BY-SA 4.0.
