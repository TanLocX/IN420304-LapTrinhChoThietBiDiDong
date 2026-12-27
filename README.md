# IN4203 · Lập trình cho thiết bị di động (MAD)

Repository lưu trữ bài thực hành, dự án mẫu và bài tập học phần **IN4203 · Lập trình cho thiết bị di động** (React Native + Expo + TypeScript).

## Cấu trúc thư mục

- [`CafeGanToi/`](./CafeGanToi/) — Dự án mẫu xuyên suốt từ Bài 1 đến Bài 10 (*Cà phê gần tôi*).
  - **Bài 1**: Khởi tạo dự án Expo + màn hình Hello World (`App.tsx`).
  - **Bài 2**: Component `CafeCard`, `props` và `useState` (`types.ts`, `components/CafeCard.tsx`, `App.tsx`).
  - **Bài 3**: Flexbox, `theme.ts` dùng chung và bố cục responsive 1–2 cột (`theme.ts`, `components/CafeCard.tsx`, `App.tsx`).
  - **Bài 4**: Điều hướng giữa các màn hình với React Navigation (Tab + Stack), truyền tham số và `FavoritesContext` (`types.ts`, `data/cafes.ts`, `context/FavoritesContext.tsx`, `navigation/AppNavigator.tsx`, `screens/*`, `components/CafeCard.tsx`, `App.tsx`).
  - **Bài 5**: Hiển thị danh sách với `FlatList`, tìm kiếm, lọc theo tag, sắp xếp, kéo để làm mới và API giả (`services/api.ts`, `components/Chip.tsx`, `screens/HomeScreen.tsx`).
  - **Bài 6**: Hiển thị tiến độ với `SkeletonCard`, `ProgressBar`, tải theo trang (`fetchCafesPage`) và `FeaturedCarousel` kèm `PaginationDots` (`services/api.ts`, `components/ProgressBar.tsx`, `components/SkeletonCard.tsx`, `components/PaginationDots.tsx`, `components/FeaturedCarousel.tsx`, `screens/HomeScreen.tsx`).
  - **Bài 7**: Định vị và bản đồ với `expo-location`, công thức khoảng cách Haversine, chip sắp xếp "Gần tôi" và tab `MapScreen` dùng `react-native-maps` (`hooks/useUserLocation.ts`, `utils/distance.ts`, `screens/MapScreen.tsx`, `screens/HomeScreen.tsx`, `components/CafeCard.tsx`, `navigation/AppNavigator.tsx`, `types.ts`).
  - **Bài 8**: Thu thập đầu vào với form đặt bàn (`TextInput`, `DateTimePicker`, `Switch`, `Chip`, `KeyboardAvoidingView`), kiểm tra dữ liệu (`validateBooking`) và `BookingsContext` (`context/BookingsContext.tsx`, `utils/validate.ts`, `screens/BookingScreen.tsx`, `screens/DetailScreen.tsx`, `screens/ProfileScreen.tsx`, `navigation/AppNavigator.tsx`, `App.tsx`, `types.ts`).
  - **Bài 9**: Màn hình Modal với hộp thoại xác nhận (`ConfirmModal`), thông báo tự ẩn (`ToastContext`), bảng hành động kéo từ dưới lên (`ActionSheet`) khi nhấn giữ thẻ và `Alert` xác nhận xóa tất cả yêu thích (`components/ConfirmModal.tsx`, `components/ActionSheet.tsx`, `context/ToastContext.tsx`, `context/FavoritesContext.tsx`, `components/CafeCard.tsx`, `screens/BookingScreen.tsx`, `screens/FavoritesScreen.tsx`, `screens/HomeScreen.tsx`, `App.tsx`).
  - **Bài 10**: Cử chỉ người dùng với `SwipeRow` (`PanResponder` vuốt xóa), biểu đồ số sao (`RatingChart`), ảnh có fallback ngoại tuyến, hiệu ứng nhấn thẻ và biểu tượng `Ionicons` (`components/SwipeRow.tsx`, `components/RatingChart.tsx`, `components/CafeCard.tsx`, `navigation/AppNavigator.tsx`, `screens/DetailScreen.tsx`, `screens/FavoritesScreen.tsx`).

## Cách chạy dự án

```bash
cd CafeGanToi
npm install
npx expo start
```
