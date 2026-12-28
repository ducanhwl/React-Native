
# Link Expo
https://snack.expo.dev/@ducanh-cdcntt18b/learningapp

#  Learning App - Bài tập React Native



## Cấu trúc project

```text
Learning App/
├── components/
│   ├── Header.js
│   ├── StatCard.js
│   ├── CourseCard.js
│   └── BottomMenu.js
├── screens/
│   ├── HomeScreen.js
│   ├── CoursesScreen.js
│   ├── NotificationsScreen.js
│   └── ProfileScreen.js
├── App.js
├── app.json
├── package.json
└── README.md
```

## Các component và thay đổi giao diện

### Header (`components/Header.js`)

**Chức năng:** Hiển thị lời chào, họ tên, MSSV và lớp; nhận dữ liệu mới từ trang Tài khoản.

```jsx
export default function Header({ profile }) {
  return (
    <View style={styles.container}>
      <Text style={styles.greeting}>Xin chào!</Text>
      <Text style={styles.name}>{profile.name}</Text>
      <Text style={styles.info}>MSSV: {profile.studentId}</Text>
      <Text style={styles.info}>Lớp: {profile.studentClass}</Text>
    </View>
  );
}
```

**Đổi màu nền, khoảng cách và bo góc:**

```jsx
container: {
  backgroundColor: '#4F46E5',
  padding: 25,
  paddingTop: 35,
  paddingBottom: 30,
  borderBottomLeftRadius: 25,
  borderBottomRightRadius: 25,
}
```

- `backgroundColor`: màu tím của Header.
- `padding`: tạo khoảng cách bên trong.
- `borderBottomLeftRadius`, `borderBottomRightRadius`: bo hai góc dưới.

**Hình ảnh (cần bổ sung ảnh chụp thực tế):**

<img width="1783" height="170" alt="{A4E0A709-F274-44C6-8C1F-BAD78A928C3E}" src="https://github.com/user-attachments/assets/25ffef97-674d-4b9b-bc81-36e7edf46183" />


###  StatCard (`components/StatCard.js`)

**Chức năng:** Hiển thị số liệu học tập dưới dạng thẻ.

```jsx
<View style={styles.statsContainer}>
  <StatCard title="Khóa học" value="2" icon="📚" />
  <StatCard title="Đang học" value="2" icon="📖" />
</View>
```

**Sắp xếp các thẻ nằm ngang:**

```jsx
statsContainer: {
  flexDirection: 'row',
  justifyContent: 'space-between',
  gap: 12,
}
```

<img width="1911" height="412" alt="{BC06760A-FA7B-4D92-AB5B-F736793CB737}" src="https://github.com/user-attachments/assets/8ffd3849-ea59-4517-9d86-f4688c8b86cf" />


###  CourseCard (`components/CourseCard.js`)

**Chức năng:** Hiển thị tên khóa học và giảng viên; có thể tái sử dụng cho nhiều môn.

```jsx
const COURSES = [
  { id: '1', title: 'React Native cơ bản', teacher: 'Trần Ngọc Minh' },
  { id: '2', title: 'Lập trình di động nâng cao', teacher: 'Trần Ngọc Minh' },
];

{COURSES.map(course => (
  <CourseCard
    key={course.id}
    title={course.title}
    teacher={course.teacher}
  />
))}
```

- `map()`: tạo thẻ giao diện từ từng phần tử trong mảng.
- `key`: định danh mỗi phần tử.

<img width="316" height="542" alt="{9B0D0F96-9F62-4013-98EE-81374E68EEAD}" src="https://github.com/user-attachments/assets/3551108a-8748-4f85-bb9c-ff7ea011cdb7" />

###  BottomMenu (`components/BottomMenu.js`)

**Chức năng:** Điều hướng giữa Trang chủ, Khóa học, Thông báo và Tài khoản.

```jsx
const menuItems = [
  { id: 'home', icon: '🏠', label: 'Trang chủ' },
  { id: 'courses', icon: '📚', label: 'Khóa học' },
  { id: 'notifications', icon: '🔔', label: 'Thông báo' },
  { id: 'profile', icon: '👤', label: 'Tài khoản' },
];

<TouchableOpacity onPress={() => onChangeTab(item.id)}>
  <Text>{item.icon}</Text>
  <Text>{item.label}</Text>
</TouchableOpacity>
```

- `TouchableOpacity`: nút có thể nhấn.
- `onChangeTab`: đổi màn hình đang chọn.

<img width="313" height="86" alt="{69568F31-F9F8-4EFB-8F76-5AFA332023FE}" src="https://github.com/user-attachments/assets/4a7f20f2-70e7-406c-9d2e-fb567f99e3b0" />


##  Các màn hình ứng dụng

###  HomeScreen (`screens/HomeScreen.js`)

**Chức năng:** Kết hợp Header, thẻ thống kê và danh sách khóa học.

```jsx
export default function HomeScreen({ profile }) {
  return (
    <ScrollView>
      <Header profile={profile} />
      <View>
        <Text>Tổng quan</Text>
        <StatCard title="Khóa học" value="2" icon="📚" />
      </View>
      <View>
        <Text>Khóa học của tôi</Text>
        {COURSES.map(course => (
          <CourseCard
            key={course.id}
            title={course.title}
            teacher={course.teacher}
          />
        ))}
      </View>
    </ScrollView>
  );
}
```

<img width="856" height="868" alt="{344BFC27-932A-4406-9E56-62ECAF57015A}" src="https://github.com/user-attachments/assets/667f217d-0acb-4cb0-aed4-d7edbd2b2415" />


###  CoursesScreen (`screens/CoursesScreen.js`)

**Chức năng:** Hiển thị khóa học, giảng viên, trạng thái và tìm kiếm theo tên.

```jsx
const [search, setSearch] = useState('');
const filteredCourses = courses.filter(course =>
  course.title.toLowerCase().includes(search.toLowerCase())
);
```

- `useState`: lưu từ khóa.
- `filter()` và `includes()`: lọc khóa học theo nội dung nhập.

<img width="843" height="801" alt="{B27FEBD5-9217-4786-8EDE-1D2E494CEB7F}" src="https://github.com/user-attachments/assets/f9a91a14-e1f5-43e6-8b7f-02a8c40af47c" />

### 5.3. NotificationsScreen (`screens/NotificationsScreen.js`)

**Chức năng:** Hiển thị thông báo và đánh dấu đã đọc khi nhấn.

```jsx
const markAsRead = id => {
  setNotifications(previous =>
    previous.map(item =>
      item.id === id ? { ...item, read: true } : item
    )
  );
};
```

<img width="847" height="864" alt="{5EBAE220-6ABF-4AA3-8EFA-0965B938640F}" src="https://github.com/user-attachments/assets/826b91d3-5995-4902-898e-103ebe08e440" />


###  ProfileScreen (`screens/ProfileScreen.js`)

**Chức năng:** Xem và chỉnh sửa họ tên, MSSV, lớp; lưu hoặc hủy thay đổi.

```jsx
const handleChange = (field, value) => {
  setForm(previous => ({ ...previous, [field]: value }));
};

const handleSave = () => {
  const updatedProfile = {
    name: form.name.trim(),
    studentId: form.studentId.trim(),
    studentClass: form.studentClass.trim(),
  };

  if (!updatedProfile.name || !updatedProfile.studentId || !updatedProfile.studentClass) {
    Alert.alert('Thông báo', 'Vui lòng nhập đầy đủ thông tin!');
    return;
  }

  setProfile(updatedProfile);
  setEditing(false);
};
```

- `trim()`: loại khoảng trắng đầu và cuối.
- `setProfile()`: cập nhật dữ liệu chung.
- `setEditing(false)`: trở về chế độ xem.

**Hình ảnh trước, trong và sau khi chỉnh sửa:**

<img width="847" height="717" alt="{2F7D327F-5C35-47DE-8225-21681E7E9514}" src="https://github.com/user-attachments/assets/b6df8262-c7c3-495b-b853-7be95b1cd2a6" />


<img width="842" height="499" alt="{7027F953-7205-408F-99E7-EE1071FCBABC}" src="https://github.com/user-attachments/assets/78d7eaea-95de-48bc-be77-2da13333de84" />


## 6. Đồng bộ dữ liệu giữa các component

Thông tin sinh viên được lưu tại `App.js` và truyền qua `props`:

```jsx
const [profile, setProfile] = useState({
  name: 'Nguyễn Văn A',
  studentId: 'SV001',
  studentClass: 'CNTT',
});

<HomeScreen profile={profile} />
<ProfileScreen profile={profile} setProfile={setProfile} />
```

**Quy trình:** Chỉnh sửa ở ProfileScreen → gọi `setProfile` → App.js cập nhật trạng thái → HomeScreen truyền dữ liệu mới cho Header.

