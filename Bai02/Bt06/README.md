# Link Expo
https://snack.expo.dev/@ducanh-cdcntt18b/scheduleapp


# ScheduleApp - Ứng dụng quản lý thời khóa biểu

##  Cấu trúc dự án

```text
ScheduleApp/
├── App.js          # Dữ liệu lịch học, state, giao diện và xử lý
├── package.json    # Khai báo các gói phụ thuộc
└── README.md       # Tài liệu ứng dụng
```

##  Dữ liệu một buổi học


```jsx
{
  id: '8',
  subject: 'Mạng máy tính',
  room: 'C3-302',
  time: '07:30 - 09:30',
  teacher: 'TS. Lê Văn Cơ',
  color: '#FFD93D',
}
```

| Thuộc tính | Ý nghĩa đối với giao diện |
|---|---|
| `id` | Mã định danh buổi học. |
| `subject` | Tên môn học. |
| `room` | Phòng học. |
| `time` | Khung giờ. |
| `teacher` | Tên giảng viên. |
| `color` | Màu gắn với buổi học. |

Dữ liệu lịch được tổ chức theo các khóa ngày; đoạn mã quan sát có ngày `5` chứa một tiết học và ngày `6` là danh sách rỗng.

## Giải thích các dòng code quản lý giao diện

###  Chọn ngày

```jsx
const [selectedDay, setSelectedDay] = useState(0);
```

- `selectedDay` lưu ngày đang chọn.
- `setSelectedDay` cập nhật ngày được chọn.
- **Kịch bản kiểm thử:** chuyển sang ngày khác và so sánh các tiết học được hiển thị.

<img width="615" height="639" alt="{D2DE2597-3F92-465E-AC48-693484BB48B1}" src="https://github.com/user-attachments/assets/d00b1c25-d864-4d9c-8b63-c418111fcf17" />

<img width="617" height="645" alt="{4ED2809F-4F94-4489-83B7-899975A73BC6}" src="https://github.com/user-attachments/assets/fe39dde9-05ae-4e70-abf0-b90ac6ce3af8" />

###  Quản lý danh sách lịch học

```jsx
const [schedule, setSchedule] = useState(DEFAULT_SCHEDULE);
```

- `schedule` chứa dữ liệu lịch học hiện tại.
- `DEFAULT_SCHEDULE` là dữ liệu khởi tạo.
- `setSchedule` dùng để cập nhật dữ liệu trong state.

<img width="1003" height="385" alt="{9CD543F1-60B0-4DED-88C0-4ED993BFF5F4}" src="https://github.com/user-attachments/assets/f6937539-061c-425b-ab3e-690d382ecbbf" />




###  Hiển thị biểu mẫu thêm/sửa

```jsx
const [modalVisible, setModalVisible] = useState(false);
const [editingLesson, setEditingLesson] = useState(null);
const [form, setForm] = useState({
  subject: '',
  room: '',
  time: '',
  teacher: '',
  color: COLORS[0],
});
```

**Giải thích:**
- `modalVisible`: quản lý trạng thái hiển thị modal.
- `editingLesson`: lưu buổi học đang được chỉnh sửa, khởi đầu là `null`.
- `form`: lưu giá trị các trường nhập.
- `color: COLORS[0]`: lấy màu mặc định từ danh sách màu.


<img width="622" height="502" alt="{85F1AD19-FE23-4283-9FDC-42BFE1665114}" src="https://github.com/user-attachments/assets/18d5c740-149c-41b8-8f59-95411bb15124" />

<img width="625" height="508" alt="{9AE399D9-90A5-4B30-9A43-6FB37366AC81}" src="https://github.com/user-attachments/assets/c9386a9b-2679-454b-9cdf-07cecc981889" />


### Xác nhận xóa

```jsx
const [confirmDelete, setConfirmDelete] = useState(null);
```

Đây là state dành cho thao tác xác nhận xóa, theo chú thích trong mã nguồn.

**Kịch bản kiểm thử:** nhấn xóa một buổi học, chụp hộp thoại xác nhận; sau khi xác nhận, chụp danh sách cập nhật.

<img width="334" height="268" alt="{1B06680F-C215-43A7-8A65-E8E934016350}" src="https://github.com/user-attachments/assets/265135d0-cb9e-4703-a284-02ccdc2accd7" />

<img width="618" height="448" alt="{1671A827-FBDF-4E17-8FD7-F4F80E7D9F1B}" src="https://github.com/user-attachments/assets/93e1f64e-866e-4ca3-8745-15270d23021d" />



### Tải dữ liệu từ bộ nhớ cục bộ


```jsx
const STORAGE_KEY = 'SCHEDULE_DATA_V2';
const [loaded, setLoaded] = useState(false);

useEffect(() => {
  (async () => {
    try {
      const raw = await AsyncStorage.getItem(STORAGE_KEY);
      // Phần xử lý tiếp theo chưa được quan sát đầy đủ.
    } catch (error) {
      // Minh họa vị trí xử lý lỗi, không phải code gốc.
    }
  })();
}, []);
```

- `STORAGE_KEY`: khóa truy cập dữ liệu đã lưu.
- `AsyncStorage.getItem(...)`: đọc chuỗi dữ liệu theo khóa.
- `loaded`: state theo dõi trạng thái tải dữ liệu; chưa xác minh cách sử dụng tiếp theo.
