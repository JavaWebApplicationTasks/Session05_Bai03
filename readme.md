[Client: Trình duyệt]
│
│ (GET) /bai2/dishes
▼
[Controller: DishController]
│
├─ 1. Gọi DishService lấy List<Dish> (Gồm cả món Còn hàng & Hết hàng)
│
├─ 2. Đóng gói vào Model: model.addAttribute("dishes", dishList)
│
▼
[View Resolver: Trỏ tới thư mục /WEB-INF/templates/]
│
▼
[View: dish-list.html]
│
├─ Bẫy dữ liệu: th:if="${#lists.isEmpty(dishes)}" -> Báo đang cập nhật.
│
├─ Render: th:unless="${#lists.isEmpty(dishes)}" -> Vẽ Table.
│  └─ Loop th:each="dish : ${dishes}"
│     └─ Xử lý trạng thái: th:if="${dish.isAvailable}" (Màu thường)
│                       / th:unless="${dish.isAvailable}" (Màu đỏ)
▼
[Client: Nhận giao diện trang web thực đơn động]