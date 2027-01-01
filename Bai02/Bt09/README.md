# Link Expo https://snack.expo.dev/@ducanh-cdcntt18b/c178e6

# FlashCardApp

Ứng dụng React Native (Expo) học từ vựng Anh – Việt bằng thẻ lật: chọn bộ từ, lật thẻ, đánh dấu "Đã nhớ" / "Cần ôn tập" và xem tổng kết.

> Ảnh chụp từ bản chạy trên trình duyệt (react-native-web), nên có thể hơi khác trên điện thoại.


## App.js

State chính:

`App.js` — dòng 20–29

```jsx
  const [selectedDeck, setSelectedDeck] = useState(null);
  const [currentIndex, setCurrentIndex] = useState(0);
  const [isFlipped, setIsFlipped] = useState(false);
  const [stats, setStats] = useState({ remembered: 0, review: 0 });
  const [marks, setMarks] = useState({});
  const [isFinished, setIsFinished] = useState(false);

  const { width } = useWindowDimensions();
  const cardWidth = Math.min(width - 48, 420);
  const cardHeight = Math.min(cardWidth * 0.65, 300);
```

App không dùng thư viện điều hướng mà đổi màn hình theo state: chưa chọn bộ → danh sách; `isFinished` → tổng kết; còn lại → màn hình học.

`App.js` — dòng 42–68

```jsx
  const handleNext = useCallback(() => {
    if (!selectedDeck) return;
    if (currentIndex < selectedDeck.cards.length - 1) {
      setCurrentIndex((i) => i + 1);
      setIsFlipped(false);
    } else {
      setIsFinished(true);
    }
  }, [selectedDeck, currentIndex]);

  const handlePrev = useCallback(() => {
    if (currentIndex > 0) {
      setCurrentIndex((i) => i - 1);
      setIsFlipped(false);
    }
  }, [currentIndex]);

  const markCard = (type) => {
    if (!currentCard) return;
    setMarks((prev) => ({ ...prev, [currentCard.id]: type }));
    setStats((prev) => ({
      ...prev,
      [type]: prev[type] + 1,
    }));
    // Tự động chuyển thẻ sau khi đánh dấu (tùy chọn)
    // handleNext();
  };
```

| Chọn bộ | Học | Tổng kết |
|---|---|---|
| <img width="286" height="422" alt="{721F962A-1483-4C21-90C1-264ADDC261AF}" src="https://github.com/user-attachments/assets/28f22909-fc0f-4c5d-a7d2-d3c1a628e543" />| <img width="287" height="579" alt="image" src="https://github.com/user-attachments/assets/a17e6421-0b4f-4800-8be5-742ff935b69b" />|<img width="277" height="522" alt="image" src="https://github.com/user-attachments/assets/9b6ce178-351f-49df-a005-4600a98f5e04" />|

## Components

### 1. DeckCard
Props: `deck`, `onPress`. Viền trái và chấm tròn lấy màu của bộ từ. Khi đang nhấn, thẻ mờ đi và thu nhỏ.

`src/components/DeckCard.js` — dòng 6–12

```jsx
    <Pressable
      onPress={onPress}
      style={({ pressed }) => [
        styles.card,
        { borderLeftColor: deck.color },
        pressed && styles.pressed,
      ]}
```

`src/components/DeckCard.js` — dòng 40–40

```jsx
  pressed: { opacity: 0.85, transform: [{ scale: 0.98 }] },
```

| Bình thường | Đang nhấn |
|---|---|
| <img width="287" height="125" alt="image" src="https://github.com/user-attachments/assets/f5acc136-d235-4d0c-9b19-748a2e2cc7ed" />|<img width="283" height="124" alt="image" src="https://github.com/user-attachments/assets/07d5d960-fbd2-4778-92e6-91b73ec408aa" />|

### 2. Flashcard
Props: `card`, `isFlipped`, `onFlip`, `width`, `height`. Hai mặt chồng lên nhau, xoay quanh trục Y bằng `Animated.spring`.

`src/components/Flashcard.js` — dòng 13–40

```jsx
  useEffect(() => {
    Animated.spring(flipAnim, {
      toValue: isFlipped ? 1 : 0,
      friction: 8,
      tension: 10,
      useNativeDriver: true,
    }).start();
  }, [isFlipped, flipAnim]);

  const frontRotate = flipAnim.interpolate({
    inputRange: [0, 1],
    outputRange: ['0deg', '180deg'],
  });

  const backRotate = flipAnim.interpolate({
    inputRange: [0, 1],
    outputRange: ['180deg', '360deg'],
  });

  const frontOpacity = flipAnim.interpolate({
    inputRange: [0, 0.5, 1],
    outputRange: [1, 0, 0],
  });

  const backOpacity = flipAnim.interpolate({
    inputRange: [0, 0.5, 1],
    outputRange: [0, 0, 1],
  });
```

`src/components/Flashcard.js` — dòng 43–56

```jsx
    <Pressable onPress={onFlip} style={{ width, height }}>
      {/* Mặt trước */}
      <Animated.View
        style={[
          styles.face,
          styles.front,
          {
            width,
            height,
            opacity: frontOpacity,
            transform: [{ perspective: 1000 }, { rotateY: frontRotate }],
            backfaceVisibility: 'hidden',
          },
        ]}
```

`src/components/Flashcard.js` — dòng 98–99

```jsx
  front: { backgroundColor: '#ffffff' },
  back: { backgroundColor: '#EEF2FF' },
```

| Mặt trước | Mặt sau |
|---|---|
| <img width="283" height="193" alt="image" src="https://github.com/user-attachments/assets/9a28938e-2fe6-453c-8ba0-9aaf2c96f20d" />|<img width="273" height="199" alt="image" src="https://github.com/user-attachments/assets/82365c77-ef46-4cd1-9591-de79f1255555" />|

Kích thước thẻ co theo màn hình, rộng tối đa 420:

`App.js` — dòng 27–29

```jsx
  const { width } = useWindowDimensions();
  const cardWidth = Math.min(width - 48, 420);
  const cardHeight = Math.min(cardWidth * 0.65, 300);
```

| Màn hình rộng 900 px |
|---|
| <img width="462" height="336" alt="image" src="https://github.com/user-attachments/assets/c61694ea-85b6-48c4-9183-083abc220607" />
 |

### 3. ProgressBar
Props: `current`, `total`. Thanh tím dài dần theo phần trăm.

`src/components/ProgressBar.js` — dòng 5–14

```jsx
  const percent = total > 0 ? (current / total) * 100 : 0;

  return (
    <View style={styles.wrapper}>
      <View style={styles.track}>
        <View style={[styles.fill, { width: `${percent}%` }]} />
      </View>
      <Text style={styles.text}>
        {current} / {total}
      </Text>
```

| Thẻ 1/5 | Thẻ 2/5 |
|---|---|
|<img width="806" height="45" alt="image" src="https://github.com/user-attachments/assets/0c223d0d-c1f9-41f4-b148-21b8fcc90532" />|<img width="560" height="345" alt="{1AF9FF11-D435-4F7C-BFC0-A3A88B956B52}" src="https://github.com/user-attachments/assets/044bf5a4-ac6b-48d3-9b5d-c079bdd042da" />|

### 4. StudyControls
Props: `canGoPrev`, `canGoNext`, `onPrev`, `onNext`, `onRemembered`, `onNeedReview`, `isMarked`. Nút được đánh dấu đổi sang màu đậm; "Quay lại" mờ ở thẻ đầu. `canGoNext` luôn là `true`, vì ở thẻ cuối "Tiếp theo" mở màn tổng kết.

`src/components/StudyControls.js` — dòng 17–37

```jsx
        <Pressable
          onPress={onNeedReview}
          style={[
            styles.markBtn,
            styles.reviewBtn,
            isMarked === 'review' && styles.activeReview,
          ]}
        >
          <Text style={styles.markText}>Cần ôn tập</Text>
        </Pressable>

        <Pressable
          onPress={onRemembered}
          style={[
            styles.markBtn,
            styles.rememberBtn,
            isMarked === 'remembered' && styles.activeRemember,
          ]}
        >
          <Text style={styles.markText}>Đã nhớ</Text>
        </Pressable>
```

`src/components/StudyControls.js` — dòng 42–56

```jsx
        <Pressable
          onPress={onPrev}
          disabled={!canGoPrev}
          style={[styles.navBtn, !canGoPrev && styles.disabled]}
        >
          <Text style={styles.navText}>Quay lại</Text>
        </Pressable>

        <Pressable
          onPress={onNext}
          disabled={!canGoNext}
          style={[styles.navBtn, styles.nextBtn, !canGoNext && styles.disabled]}
        >
          <Text style={[styles.navText, styles.nextText]}>Tiếp theo</Text>
        </Pressable>
```

`src/components/StudyControls.js` — dòng 76–79

```jsx
  reviewBtn: { backgroundColor: '#FEF3C7' },
  rememberBtn: { backgroundColor: '#D1FAE5' },
  activeReview: { backgroundColor: '#F59E0B' },
  activeRemember: { backgroundColor: '#10B981' },
```

`src/components/StudyControls.js` — dòng 90–90

```jsx
  disabled: { opacity: 0.4 },
```

| Chưa đánh dấu | Cần ôn tập |
|---|---|
| <img src="docs/screenshots/c-ctl.png" width="300"> | <img src="docs/screenshots/c-ctl-review.png" width="300"> |

| Đã nhớ | Sang thẻ 2 |
|---|---|
| <img src="docs/screenshots/c-ctl-rem.png" width="300"> | <img src="docs/screenshots/c-ctl-card2.png" width="300"> |

### 5. ResultSummary
Props: `stats`, `total`, `onRestart`, `onBackToDecks`. Khi xuất hiện, màn hình mờ dần vào và khung phóng to (ảnh chụp sau khi hiệu ứng xong). Biểu tượng theo độ chính xác: từ 80% là 🎉, từ 50% là 💪, còn lại là 📚.

`src/components/ResultSummary.js` — dòng 14–32

```jsx
  useEffect(() => {
    Animated.parallel([
      Animated.spring(scaleAnim, {
        toValue: 1,
        friction: 5,
        tension: 80,
        useNativeDriver: true,
      }),
      Animated.timing(fadeAnim, {
        toValue: 1,
        duration: 400,
        useNativeDriver: true,
      }),
    ]).start();
  }, [scaleAnim, fadeAnim]);

  const remembered = stats.remembered || 0;
  const review = stats.review || 0;
  const accuracy = total > 0 ? Math.round((remembered / total) * 100) : 0;
```

`src/components/ResultSummary.js` — dòng 36–39

```jsx
      <Animated.View style={[styles.card, { transform: [{ scale: scaleAnim }] }]}>
        <Text style={styles.emoji}>
          {accuracy >= 80 ? '🎉' : accuracy >= 50 ? '💪' : '📚'}
        </Text>
```

| Kết quả |
|---|
| <img src="docs/screenshots/08-summary.png" width="300"> |

## Lỗi đã biết

**Đánh dấu một thẻ nhiều lần bị cộng dồn.** `markCard` luôn tăng `stats`, nên bấm "Đã nhớ" 6 lần trong bộ 5 thẻ cho ra 120%. Đổi ý từ "Cần ôn" sang "Đã nhớ" cũng bị tính cả hai.

| Độ chính xác 120% |
|---|
| <img src="docs/screenshots/09-summary-bug.png" width="300"> |

Cách sửa đề xuất trong `App.js` (chưa áp dụng vào code): bỏ state `stats`, tính từ `marks`.

```jsx
const stats = Object.values(marks).reduce(
  (s, type) => ({ ...s, [type]: s[type] + 1 }),
  { remembered: 0, review: 0 }
);
```

Khi đó xoá luôn `setStats` trong `startDeck` và `markCard`.

Ngoài ra, tiến độ học mất khi tải lại app.
