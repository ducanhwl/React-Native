**Link Expo:** https://snack.expo.dev/@ducanh-cdcntt18b/dec63b

# TravellingApp – Bt08 · Ứng dụng khám phá địa điểm du lịch (React Native + Expo)

---

## Các Component

###  DestinationCard – Card địa điểm, 1 cột (mobile) / 2 cột (tablet), đổi trạng thái yêu thích

| Dòng code chính | Hình ảnh |
|---|---|
| `const cardWidth = width >= 768 ? '48%' : '100%';` | ![Card 1 cột](screenshots/02-destination-card-mobile.png) |
| `<TouchableOpacity style={[styles.card, { width: cardWidth }]} onPress={onPress}>` | ![Card 2 cột](screenshots/02-destination-card-tablet.png) |
| `<Image source={{ uri: destination.image }} style={styles.image} />` | ![Card ảnh](screenshots/02-destination-card-image.png) |
| `<Text style={styles.name}>{destination.name}</Text>` | ![Card tên](screenshots/02-destination-card-name.png) |
| `<Text style={styles.rating}> {destination.rating}</Text>` | ![Card rating](screenshots/02-destination-card-rating.png) |
| `<TouchableOpacity onPress={onFavoritePress} style={styles.favoriteBtn}>` | ![Card nút yêu thích](screenshots/02-destination-card-favbtn.png) |
| `{isFavorite ? ' Đã yêu thích' : ' Yêu thích'}` | ![Card trạng thái yêu thích](screenshots/02-destination-card-favstate.png) |

###  CategoryList – Dãy chip danh mục ngang, đổi màu khi chọn

| Dòng code chính | Hình ảnh |
|---|---|
| `<FlatList data={categories} horizontal showsHorizontalScrollIndicator={false} .../>` | ![CategoryList ngang](screenshots/03-category-list.png) |
| `const active = item === selected;` | ![Category chip thường](screenshots/03-category-chip-normal.png) |
| `<TouchableOpacity style={[styles.chip, active && styles.chipActive]}>` | ![Category chip active](screenshots/03-category-chip-active.png) |
| `backgroundColor: '#E3F2FD' → '#1E88E5' | color: '#1E88E5' → '#fff'` | ![Category so sánh](screenshots/03-category-compare.png) |

### 3.4. FavoriteCard – Card ngang trong danh sách yêu thích, nút xóa ✕

| Dòng code chính | Hình ảnh |
|---|---|
| `<TouchableOpacity style={styles.card} onPress={onPress}>` | ![FavoriteCard](screenshots/04-favorite-card.png) |
| `<Image source={{ uri: destination.image }} style={styles.image} />` | ![FavoriteCard ảnh](screenshots/04-favorite-card-image.png) |
| `<Text style={styles.rating}>⭐ {destination.rating}</Text>` | ![FavoriteCard rating](screenshots/04-favorite-card-rating.png) |
| `<TouchableOpacity style={styles.removeBtn} onPress={onRemove}><Text>✕</Text></TouchableOpacity>` | ![FavoriteCard nút xóa](screenshots/04-favorite-card-remove.png) |
| `flexDirection: 'row' | width: 80, height: 80 | borderRadius: 16, backgroundColor: '#FFEBEE'` | ![FavoriteCard style](screenshots/04-favorite-card-style.png) |

### 3.5. ProfileInfo – Thông tin cá nhân + thống kê chuyến đi / yêu thích

| Dòng code chính | Hình ảnh |
|---|---|
| `<Image source={{ uri: avatar }} style={styles.avatar} />` | ![ProfileInfo avatar](screenshots/05-profile-info-avatar.png) |
| `<Text style={styles.name}>{name}</Text>` | ![ProfileInfo tên](screenshots/05-profile-info-name.png) |
| `<Text style={styles.email}>{email}</Text>` | ![ProfileInfo email](screenshots/05-profile-info-email.png) |
| `<View style={styles.statsRow}>` | ![ProfileInfo stats](screenshots/05-profile-info-stats.png) |
| `<View style={styles.statItem}><Text style={styles.statNumber}>{trips}</Text></View>` | ![ProfileInfo chuyến đi](screenshots/05-profile-info-trips.png) |
| `<View style={styles.divider} />` | ![ProfileInfo divider](screenshots/05-profile-info-divider.png) |

---

##  Màn hình chính – Code & Hình ảnh giao diện

###  HomeScreen (Tab Trang chủ)

| Dòng code chính | Hình ảnh |
|---|---|
| `const numColumns = width >= 768 ? 2 : 1;` 
| `<FlatList key={numColumns} numColumns={numColumns} data={filtered} .../>` 
| `const filtered = selectedCategory === 'Tất cả' ? destinations : destinations.filter(d => d.category === selectedCategory);`
| `<TravelHeader title="Khám phá du lịch" />`
| `<CategoryList categories={categories} selected={selectedCategory} onSelect={setSelectedCategory} />` 
| `onPress={() => navigation.navigate('Detail', { destination: item })}`

<img width="1907" height="1016" alt="{FD331684-01FC-456B-B60E-9F58366F0EC7}" src="https://github.com/user-attachments/assets/315b76ba-53f5-4794-9b09-adb2c11a1025" />



###  FavoritesScreen (Tab Yêu thích)

| Dòng code chính | Hình ảnh |
|---|---|
| `const favoriteDestinations = destinations.filter(d => favorites.includes(d.id));` 
| `<FavoriteCard destination={item} onPress={...} onRemove={() => toggleFavorite(item.id)} />`
| `<Text style={styles.empty}>Chưa có địa điểm yêu thích nào.</Text>` 
| `onRemove={() => toggleFavorite(item.id)}` 

<img width="742" height="651" alt="{106431DA-E611-4B5D-8CAE-8D97DB93BBDA}" src="https://github.com/user-attachments/assets/9a33d782-0508-4b33-b84e-7a5c3c1d7d5d" />



###  ProfileScreen (Tab Cá nhân)
<img width="753" height="654" alt="{6CA1AAEB-AEF0-427B-931A-6AB4F15934D9}" src="https://github.com/user-attachments/assets/00be8824-ac52-419f-ac77-214891c5ae52" />


| Dòng code chính | Hình ảnh |
|---|---|
| `<ScrollView style={styles.container}><ProfileInfo /></ScrollView>` 

### 4.4. DetailScreen (Stack con)
<img width="762" height="635" alt="{97919483-4FCE-4B20-975D-CE6EA9C63201}" src="https://github.com/user-attachments/assets/afceff88-bf22-4998-bb8e-0aa9237dac66" />


| Dòng code chính | Hình ảnh |
|---|---|
| `const { destination } = route.params;` 
| `const imageHeight = width >= 768 ? 360 : 240;` 
| `<Image source={{ uri: destination.image }} style={[styles.image, { height: imageHeight }]} />` 
| `<Text style={styles.name}>{destination.name}</Text>`
| `<Text style={styles.description}>{destination.description}</Text>` 


## 5. Hệ thống điều hướng 

### 5.1. Drawer Navigation (gốc)

| Dòng code chính | Hình ảnh |
|---|---|
| `const Drawer = createDrawerNavigator();` 
| `<Drawer.Screen name="Giới thiệu" component={AboutScreen} />` 
| `<Drawer.Screen name="Cài đặt" component={SettingsScreen} />` 
| `<Drawer.Screen name="Liên hệ" component={ContactScreen} />` 

###  Tab Navigation (trong Drawer)

| Dòng code chính | Hình ảnh |
|---|---|
| `const Tab = createBottomTabNavigator();` 
| `<Tab.Screen name="HomeTab" options={{ title: 'Trang chủ' }}>` 
| `<Tab.Screen name="FavoritesTab" options={{ title: 'Yêu thích' }}>` 
| `<Tab.Screen name="ProfileTab" component={ProfileScreen} options={{ title: 'Cá nhân' }}>` 
| `tabBarActiveTintColor: '#1E88E5' | tabBarInactiveTintColor: '#9E9E9E'` 

###  Stack Navigation (bao Tab, mở Detail)

| Dòng code chính | Hình ảnh |
|---|---|
| `const Stack = createNativeStackNavigator();`
| `<Stack.Screen name="MainTabs" options={{ headerShown: false }}>` 
| `<Stack.Screen name="Detail" component={DetailScreen} options={{ title: 'Chi tiết địa điểm' }}>` 

###  Kết hợp 3 tầng trong App.js

| Dòng code chính | Hình ảnh |
|---|---|
| `const [favorites, setFavorites] = useState([]);` 
| `const toggleFavorite = (id) => setFavorites(prev => prev.includes(id) ? prev.filter(i => i !== id) : [...prev, id]);`
| `<Drawer.Navigator>` → `<Drawer.Screen name="Trang chủ">` → `<HomeStack>` → `<Stack.Navigator>` → `<MainTabs>` → `<Tab.Navigator>` 
| `favorites` truyền xuống: `HomeStack → MainTabs → HomeScreen / FavoritesScreen` 

