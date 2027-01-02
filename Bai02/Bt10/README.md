<img width="1162" height="601" alt="{F8BE31D5-08E3-404A-B827-AA0DC6077E5F}" src="https://github.com/user-attachments/assets/0baf060d-3137-489b-9f88-9be375aca7c5" /># Link Expo: https://snack.expo.dev/@ducanh-cdcntt18b/bai02bt10shoppingapp


# Bài tập 10 - ShoppingApp (React Native + Redux)


### Redux (cartSlice)
Lưu giỏ hàng dùng chung cho mọi màn hình.

```js
  reducers: {
    addToCart: (state, { payload }) => {
      const found = state.items.find((i) => i.id === payload.id);
      if (found) found.quantity += 1;
      else state.items.push({ ...payload, quantity: 1 });
    },
    increase: (state, { payload }) => {
      const item = state.items.find((i) => i.id === payload);
      if (item) item.quantity += 1;
    },
    decrease: (state, { payload }) => {
      const item = state.items.find((i) => i.id === payload);
      if (item && item.quantity > 1) item.quantity -= 1;
    },
    removeItem: (state, { payload }) => {
      state.items = state.items.filter((i) => i.id !== payload);
    },
    clearCart: (state) => {
      state.items = [];
    },
  },
});
```

| Trước | Sau |
|---|---|
|<img width="721" height="61" alt="{0068464E-EE80-4A8B-A71F-E4472F461BC4}" src="https://github.com/user-attachments/assets/23bef8ed-d89a-4689-b318-3154f5484cc7" />|<img width="730" height="46" alt="{7C76E485-CA6A-4DE9-A5A5-0F1DBE1B14E2}" src="https://github.com/user-attachments/assets/27fbfffd-f1d1-4d6c-9901-3f85f48d1223" />|

### ProductCard + danh sách
Số cột đổi theo bề rộng cửa sổ: 2, 3 hoặc 4.

```js
  const columns = width >= 1000 ? 4 : width >= 650 ? 3 : 2;
  const cardWidth = (width - 12 * (columns + 1)) / columns;
```

| Trước | Sau |
|---|---|
|<img width="564" height="449" alt="{682A0789-4827-475F-AAF2-E98583035B4C}" src="https://github.com/user-attachments/assets/829e0f61-72ca-4ef9-ac55-de534436fbb1" />|<img width="1162" height="601" alt="{F8BE31D5-08E3-404A-B827-AA0DC6077E5F}" src="https://github.com/user-attachments/assets/69e27d1d-da82-468c-94dc-0b26d20e5215" />|

### ProductDetail
Màn hình rộng từ 700 thì ảnh và thông tin nằm ngang.

```js
    <ScrollView contentContainerStyle={[s.page, wide && s.wide]}>
      <View style={[s.image, wide && { flex: 1 }]}>
        <Image source={product.image} style={s.photo} />
      </View>
      <View style={[s.info, wide && { flex: 1 }]}>
        <Text style={s.name}>{product.name}</Text>
        <Text style={s.price}>{formatVND(product.price)}</Text>
        <Text style={s.desc}>{product.desc}</Text>
        <Button title="Thêm vào giỏ" onPress={() => dispatch(addToCart(product))} />
      </View>
    </ScrollView>
  );
}
```

| Trước | Sau |
|---|---|
|<img width="460" height="652" alt="{CFB024C2-D8AE-4760-A293-C1D25FF42748}" src="https://github.com/user-attachments/assets/a1a169ab-f8eb-49bf-a1c4-25d611917d54" />|<img width="768" height="614" alt="{A815D8D8-87CF-4576-B4F0-1D776BDB9396}" src="https://github.com/user-attachments/assets/84d00b7b-0cd5-415d-ba49-230363e04f86" />
|

### CartBadge
Số trên biểu tượng giỏ tự cập nhật, ẩn khi giỏ trống.

```js
  const count = useSelector(selectCount);
  return (
    <Pressable onPress={onPress} style={s.wrap} accessibilityLabel={`Giỏ hàng, ${count} sản phẩm`}>
      <Text style={s.icon}>🛒</Text>
      {count > 0 && (
        <View style={s.badge}>
          <Text style={s.text}>{count > 99 ? '99+' : count}</Text>
        </View>
      )}
    </Pressable>
  );
}
```

| Trước | Sau |
|---|---|
|<img width="766" height="53" alt="{CC3CC283-EA8B-4B58-ABBA-85E4E2117DF5}" src="https://github.com/user-attachments/assets/d5d46f42-b9ab-4a07-a619-f21c6ac8fd86" />|<img width="771" height="58" alt="{CE941577-E02E-4AFE-8DEA-A822D4473309}" src="https://github.com/user-attachments/assets/f4363608-4416-474d-8625-cbd785c27e1e" />|

### CartItem
Tăng, giảm (tối thiểu 1) và xóa sản phẩm.

```js
  const dispatch = useDispatch();
  const btn = (label, action) => (
    <Pressable style={s.btn} onPress={() => dispatch(action(item.id))}>
      <Text style={s.btnText}>{label}</Text>
    </Pressable>
  );
  return (
    <View style={s.row}>
      <Text style={s.icon}>{item.icon}</Text>
      <View style={s.info}>
        <Text style={s.name}>{item.name}</Text>
        <Text>{formatVND(item.price * item.quantity)}</Text>
        <View style={s.actions}>
          {btn('−', decrease)}
          <Text style={s.qty}>{item.quantity}</Text>
          {btn('+', increase)}
          <Pressable onPress={() => dispatch(removeItem(item.id))}>
            <Text style={s.remove}>Xóa</Text>
          </Pressable>
        </View>
      </View>
    </View>
  );
}
```

| Trước | Sau |
|---|---|
|<img width="763" height="205" alt="{F34A5542-851A-4C52-A9E1-5E50AC72D458}" src="https://github.com/user-attachments/assets/13e81226-0bf6-47c7-a26e-b3dfb1ab7caa" />|<img width="764" height="663" alt="{491F56C8-3127-4D6A-835A-5B481F21AB4C}" src="https://github.com/user-attachments/assets/2784bff7-01f6-49df-b782-a67f47e5b810" />|

### CartSummary
Tự tính tổng số lượng và tổng tiền.

```js
  const count = useSelector(selectCount);
  const total = useSelector(selectTotal);
  return (
    <View style={s.box}>
      <Text>Tổng số lượng: {count}</Text>
      <Text style={s.total}>Tổng tiền: {formatVND(total)}</Text>
    </View>
  );
}
```

| Trước | Sau |
|---|---|
|<img width="755" height="653" alt="{30911073-05F0-4D53-ABC2-EC6DFD721B97}" src="https://github.com/user-attachments/assets/7e2d587b-e8c6-4369-ad04-4faba8c00bb5" />|<img width="760" height="641" alt="{8B84A282-44D7-4766-822A-70C862DD78F8}" src="https://github.com/user-attachments/assets/4da58e54-64d9-4348-8c13-fc191fb6b0e9" />
|

### Checkout
Kiểm tra thông tin, báo đặt hàng thành công, xóa giỏ.

```js
  const order = () => {
    if (!form.name.trim() || !form.address.trim() || !/^0\d{9}$/.test(form.phone)) {
      return setError('Nhập đủ họ tên, địa chỉ và số điện thoại 10 số (bắt đầu bằng 0).');
    }
    dispatch(clearCart());
    setDone(true);
  };
```

| Trước | Sau |
|---|---|
|<img width="763" height="409" alt="{D19A2076-FF0C-4D47-9E25-2FFF8D7021CD}" src="https://github.com/user-attachments/assets/faf38503-987a-4bad-aad9-11b0766d8774" />|<img width="764" height="284" alt="{5E2BC913-8E09-4471-81DC-528EDFF6D087}" src="https://github.com/user-attachments/assets/b4e48d5a-0aca-460f-910d-92707083d3d9" />|


