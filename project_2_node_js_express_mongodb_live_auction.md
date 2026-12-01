# PROJECT 2: REAL-TIME LIVE AUCTION SYSTEM & RATE LIMITER
> **Kiến trúc:** Node.js (Express) + MongoDB (Mongoose) + Socket.io + ReactJS  
> **Mô hình Backend:** Layered REST API (`Routes -> Middlewares -> Controllers -> Services -> Models -> Sockets -> Utils`)  
> **Thời lượng thực hiện:** 2 Tuần (14 ngày)  
> **Mục tiêu:** Ôn luyện Asynchronous Node.js, Event Loop, WebSocket Real-time, thiết kế NoSQL Document, và các Thuật toán CSD tự viết tay (Max-Heap, Sliding Window Rate Limiter).

---

## I. TỔNG QUAN VÀ MỤC TIÊU KỸ THUẬT

### 1. Bài toán nghiệp vụ
Hệ thống đấu giá sản phẩm thời gian thực. Người bán tạo phiên đấu giá (thời gian bắt đầu/kết thúc, giá khởi điểm). Người mua tham gia trả giá (Bid). Mức giá mới phải cao hơn mức giá hiện tại. Khi thời gian kết thúc, người trả giá cao nhất sẽ chiến thắng.

### 2. Các điểm sáng Kỹ thuật & CSD tự code tay
* **Quản lý giá cao nhất bằng Max-Heap (`PriorityQueue` thuần JS):** Với mỗi phiên đấu giá active, hệ thống duy trì một **Max-Heap** trong RAM để lấy ra mức giá cao nhất hiện tại trong $O(1)$ và cập nhật lượt trả giá mới trong $O(\log N)$.
* **Sliding Window Log Rate Limiter Middleware:** Chặn bot hoặc người dùng spam nút "Trả giá" (Bid) liên tục bằng Middleware tự viết trong Express (dùng `Map` + `Queue` lưu timestamp), giới hạn tối đa 3 lượt Bid trong 5 giây cho mỗi user mà không cần thư viện ngoài.
* **Thời gian thực với Socket.io:** Khi bất kỳ ai đặt mức giá mới thành công, Socket.io sẽ broadcast ngay lập tức mức giá và tên người dẫn đầu đến toàn bộ client đang mở phiên đấu giá đó mà không cần reload lại trang.
* **Tối ưu NoSQL Aggregation Pipeline:** Viết các câu lệnh MongoDB Aggregation để thống kê danh mục sản phẩm đấu giá thành công nhất và doanh thu của từng người bán.

---

## II. CẤU TRÚC THƯ MỤC CÔNG TRÌNH (LAYERED ARCHITECTURE)

```text
src/
├── config/          # Kết nối DB (db.js), cấu hình JWT và Env
├── models/          # Mongoose Schemas (user.model.js, auction.model.js)
├── routes/          # Định nghĩa API routes (auth.route.js, auction.route.js)
├── middlewares/     # JWT Verify, Error Handler, RateLimiter Middleware
├── controllers/     # Hứng request, validate DTO, gọi Service, trả response
├── services/        # Xử lý logic nghiệp vụ đấu giá, tương tác DB & Max-Heap
├── sockets/         # Xử lý sự kiện Real-time (auction.socket.js)
├── utils/           # Thuật toán CSD thuần (MaxHeap.js, SlidingWindow.js)
└── app.js           # Khởi tạo Server Express & Socket.io
```

---

## III. THIẾT KẾ MONGODB SCHEMA (NoSQL)

```javascript
// 1. User Schema (users collection)
const userSchema = new mongoose.Schema({
  username: { type: String, required: true, unique: true },
  email: { type: String, required: true, unique: true },
  password: { type: String, required: true },
  role: { type: String, enum: ['USER', 'ADMIN'], default: 'USER' }
}, { timestamps: true });

// 2. Auction Schema (Mô hình Embedding: Nhúng danh sách Bids vào Auction)
const bidSchema = new mongoose.Schema({
  bidder: { type: mongoose.Schema.Types.ObjectId, ref: 'User', required: true },
  bidderName: { type: String, required: true },
  amount: { type: Number, required: true },
  timestamp: { type: Date, default: Date.now }
});

const auctionSchema = new mongoose.Schema({
  title: { type: String, required: true },
  description: String,
  imageUrl: String,
  startingPrice: { type: Number, required: true },
  currentHighestBid: { type: Number, required: true },
  seller: { type: mongoose.Schema.Types.ObjectId, ref: 'User', required: true },
  winner: { type: mongoose.Schema.Types.ObjectId, ref: 'User', default: null },
  status: { 
    type: String, 
    enum: ['UPCOMING', 'ACTIVE', 'ENDED'], 
    default: 'UPCOMING' 
  },
  startTime: { type: Date, required: true },
  endTime: { type: Date, required: true },
  bids: [bidSchema] // Array of Embedded Documents
}, { timestamps: true });

// Indexing hỗ trợ tìm kiếm phiên đang chạy nhanh hơn
auctionSchema.index({ status: 1, endTime: 1 });
```

---

## IV. CHI TIẾT THUẬT TOÁN TỰ CODE TAY (THUẦN JAVASCRIPT)

### 1. Max-Heap cho Quản lý Giá Đấu Giá (`src/utils/MaxHeap.js`)
* **Ý tưởng:** Xây dựng một Cấu trúc dữ liệu Heap bằng mảng trong JS để lưu trữ các object `{ bidderId, amount, timestamp }`.
* **Cài đặt:** Tự viết các hàm `parent()`, `leftChild()`, `rightChild()`, `heapifyUp()`, và `heapifyDown()`.
* **Độ phức tạp:** Thêm lượt Bid mới vào Heap mất $O(\log N)$, lấy ra mức giá cao nhất hiện tại mất $O(1)$.

### 2. Custom Rate Limiting Middleware (`src/middlewares/rateLimiter.middleware.js`)
* **Thuật toán:** Sliding Window Log.
* **Cài đặt:**
  * Khởi tạo `const userRequestsMap = new Map();` trong bộ nhớ RAM của Server.
  * Mỗi khi gửi request `POST /api/auctions/:id/bid`:
    1. Lấy `userId` từ JWT Token và timestamp hiện tại `now = Date.now()`.
    2. Lấy mảng timestamp cũ từ Map. Loại bỏ các giá trị $< (now - 5000\text{ms})$.
    3. Nếu độ dài mảng còn lại $\ge 3$: Ném lỗi `429 Too Many Requests` (Quá nhiều lượt đặt giá trong 5 giây).
    4. Ngược lại: Đẩy `now` vào mảng và gọi `next()`.

---

## V. CHIẾN LƯỢC FRONTEND CHO NGUỜI "RÉN FRONTEND"

* **Thư viện UI:** Dùng **React-Bootstrap** hoặc **Ant Design** (dùng component sẵn 100%).
* **Giao diện chỉ gồm đúng 3 Màn hình đơn giản:**
  1. **Màn hình Đăng ký / Đăng nhập:** Form đơn giản.
  2. **Trang Danh sách Phiên Đấu giá:** Render danh sách Card gồm ảnh sản phẩm, giá hiện tại và đếm ngược thời gian.
  3. **Trang Chi tiết Phiên Đấu giá (Real-time Core):**
     * **Đồng hồ đếm ngược:** Dùng `useEffect` đếm ngược đến `endTime`.
     * **Thông tin giá:** Hiển thị mức giá cao nhất (`currentHighestBid`) và tên người đang dẫn đầu.
     * **Ô nhập giá & Nút Bid:** Form gồm 1 input số và 1 nút bấm "Trả Giá".
     * **Bảng Lịch sử Bid (Real-time):** Một danh sách (`List` / `Table`) hiển thị các lượt bid mới nhất. Khi ai đó ở xa đặt giá, Socket.io bắn sự kiện `new_bid` làm danh sách này tự nhảy lên dòng mới mà **không tốn dòng CSS nào**.

---

## VI. LỘ TRÌNH 14 NGÀY THỰC HIỆN

| Ngày | Hạng mục Backend | Hạng mục Frontend / Deploy |
| :--- | :--- | :--- |
| **Ngày 1** | Setup Node.js (Express), MongoDB kết nối Mongoose, cấu hình Dotenv & thư mục Layered (`routes/controllers/services...`). | Setup ReactJS với Vite + React-Bootstrap / Antd. |
| **Ngày 2-3** | Code `auth.route.js`, `auth.controller.js`, `auth.service.js` với JWT & Bcrypt password hash. | Dựng trang Login & Register, cấu hình Axios Interceptor lưu Token. |
| **Ngày 4-5** | Code CRUD cho phiên đấu giá (`auction.route.js`, `auction.service.js`). Viết MongoDB Aggregation thống kê top sản phẩm. | Dựng trang Danh sách Phiên đấu giá (dùng component `Card` đơn giản). |
| **Ngày 6-8** | **[CORE CSD]** Tự viết `MaxHeap.js` để quản lý giá và `rateLimiter.middleware.js` (Sliding Window Log) chặn spam bid. Viết file test độc lập bằng Node. | Dựng Trang Chi tiết Đấu giá (gồm ô nhập tiền Bid và danh sách lịch sử trả giá). |
| **Ngày 9-10**| Tích hợp **Socket.io** (`auction.socket.js`): Bắt sự kiện `join_auction`, `place_bid` và broadcast `bid_updated` tới mọi client trong room. | Kết nối Socket.io-client vào React component: Cập nhật giá cao nhất & lịch sử trả giá real-time. |
| **Ngày 11-12**| Viết background job đơn giản (dùng `setInterval` hoặc `node-cron`) kiểm tra phiên hết giờ để tự cập nhật `status = ENDED` và chốt `winner`. | Bổ sung đếm ngược thời gian (Countdown timer) ở Frontend. |
| **Ngày 13-14**| Đóng gói Docker với `docker-compose.yml` (Node.js App + MongoDB container), deploy bản chạy thật. | Ôn lại luồng Event Loop Node.js, kiểm tra toàn bộ code và chuẩn bị trả lời phỏng vấn. |

---

## VII. CÂU HỎI PHỎNG VẤN TRỌNG TÂM CHO PROJECT NÀY

1. *Tại sao em lại chọn mô hình Embedding (nhúng danh sách Bids vào Document Auction) thay vì tách ra một Collection `bids` riêng trong MongoDB?*
2. *Event Loop trong Node.js hoạt động như thế nào? Xử lý bất đồng bộ trong hàm `placeBid` được vận hành ra sao dưới nền?*
3. *Cách em xử lý bài toán Race Condition khi 2 người dùng cùng bấm Bid một mức giá ở đúng cùng một mili-giây?*
4. *Thuật toán Rate Limiting Sliding Window của em khác gì so với thuật toán Fixed Window? Ưu/nhược điểm là gì?*