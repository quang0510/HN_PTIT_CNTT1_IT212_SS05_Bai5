1. Mô tả ngắn gọn ý đồ thiết kế quy trình 3 bước của bạn.
   Quy trình 3 bước này được thiết kế theo tư duy Kiến trúc hệ thống thực chiến (Production-Ready Architecture), dẫn dắt AI đi từ lý thuyết cốt lõi, nâng cấp lên quy mô phân tán, và cuối cùng là hiện thực hóa bằng mã nguồn có khả năng chống chịu lỗi (Fault-tolerance).

   Bước 1 (Nền tảng): Ngăn chặn việc nhảy vào viết code ngay bằng cách ép AI phân tích bản chất toán học và thuật toán. Việc hiểu rõ Token Bucket khác gì Fixed Window giúp ta chọn đúng cấu trúc dữ liệu cho bước sau.

   Bước 2 (Mở rộng quy mô): Đưa bài toán từ môi trường Single-node (Phòng thí nghiệm) ra môi trường Cluster thực tế. Bước này kiểm tra tư duy xử lý bất đồng bộ, Race Condition và tính đồng nhất dữ liệu phân tán thông qua Redis.

   Bước 3 (Hiện thực hóa & Phòng thủ): Sinh mã nguồn nhưng ép kèm cấu trúc tư duy (Chain of Thought). Điểm mấu chốt ở bước này là "Kiến trúc phòng thủ (Defensive Programming)" – xử lý kịch bản thảm họa khi Redis sập (Fallback) để đảm bảo tính sẵn sàng cao (High Availability) của cổng API Gateway.

2. Nội dung của 3 Prompt tương ứng với các bước trên.
   Prompt Bước 1: Tư vấn và lựa chọn thuật toán
   Vai trò: Hãy đóng vai trò là một Principal System Architect.
   Bối cảnh: Tôi đang thiết kế tính năng Rate Limiting cho API Gateway của ứng dụng tài chính "SafePay". Quy tắc: Mỗi API Key chỉ được phép gửi tối đa 100 requests/phút, nếu vượt quá sẽ trả về HTTP Status 429.
   Nhiệm vụ: Hãy phân tích, giải thích nguyên lý hoạt động và lập bảng so sánh Trade-offs (Ưu/Nhược điểm) của ít nhất 2 thuật toán Rate Limiting phổ biến: Token Bucket và Fixed Window Counter khi triển khai trong hệ sinh thái Java. Hãy chỉ ra thuật toán nào có nguy cơ bị hiện tượng "Burst Traffic" (bùng nổ tải ở ranh giới thời gian).

   Prompt Bước 2: Phân tích kịch bản giả định (Distributed Scenario)
   Vai trò: Hãy đóng vai trò là một Cloud Infrastructure Engineer chuyên nghiệp.
   Bối cảnh: Tiếp tục bài toán Rate Limiter cho "SafePay". Hiện tại, hệ thống đã được mở rộng lên cụm 3 máy chủ (Distributed System) chạy sau một Load Balancer. Nếu lưu trữ biến đếm (Counters/Tokens) trong Local Memory (như ConcurrentHashMap hay Caffeine Cache) của từng node, dữ liệu giới hạn tần suất sẽ bị sai lệch hoàn toàn khi request bị phân tán.
   Nhiệm vụ (What-if Scenario): Hãy phân tích rủi ro của giải pháp lưu trữ cục bộ này. Từ đó, hãy đề xuất một giải pháp kiến trúc phân tán sử dụng Redis làm kho lưu trữ tập trung. Hãy giải thích cơ chế giải quyết bài toán Race Condition khi nhiều node Spring Boot cùng đọc/ghi một API Key trên Redis tại một thời điểm (Gợi ý: Redis Lua Script hoặc Redis Cell).

   Prompt Bước 3: Thiết kế Prompt sinh mã nguồn CoT (Code Generation)
   Vai trò: Hãy đóng vai trò là một Senior Java Developer kiêm Chuyên gia bảo mật hệ thống.
   Bối cảnh: Tôi đã chốt phương án sử dụng Redis phối hợp với thuật toán Token Bucket (hoặc Fixed Window tùy bạn chọn tối ưu) để làm Rate Limiter phân tán cho SafePay.
   Nhiệm vụ: Hãy áp dụng cấu trúc suy nghĩ từng bước (Chain of Thought - CoT) để viết một class Java Spring Boot hoàn chỉnh (sử dụng Spring Data Redis).
   Ràng buộc cứng:
   Sử dụng BigDecimal hoặc cấu trúc số nguyên an toàn nếu tính toán token, đồng thời sử dụng Redis Lua Script để đảm bảo tính nguyên tử (Atomicity), tránh Race Condition.
   Xử lý kiến trúc phòng thủ (Fault-tolerance): Nếu Redis đột ngột gặp sự cố (Sập nguồn, mất kết nối mạng), hệ thống không được phép treo hoặc ném lỗi 500 ra ngoài. Hãy viết cơ chế Fallback (ví dụ: Chuyển sang cho phép đi qua (Fail-open) kèm ghi log cảnh báo, hoặc dùng Local Rate Limiter tạm thời).
   Tích hợp thư viện Lombok và sử dụng @Slf4j để log chi tiết trạng thái: Khi API bị block (HTTP 429), khi Redis lỗi và kích hoạt chế độ Fallback.

3. Minh chứng thực tế: Bắt buộc chạy thực tế với AI và sao chép toàn bộ log chat (text log/markdown block) của cả 3 lượt chat trực tiếp vào file làm bài (tuyệt đối không nộp link chia sẻ hoặc ảnh chụp màn hình). Log chat phải thể hiện rõ:
   1. Phần so sánh các thuật toán ở Bước 1.
      Chào bạn, một bài toán rất kinh điển nhưng luôn cân não trong thiết kế hệ thống tài chính. Với vai trò là một Principal System Architect, tôi đánh giá cao việc bạn đặt vấn đề Rate Limiting ngay từ đầu cho "SafePay" – nơi mà tính toàn vẹn, tính sẵn sàng cao (High Availability) và khả năng chống nghẽn là yếu tố sống còn.

Với yêu cầu **100 requests/phút per API Key**, dưới đây là phân tích chuyên sâu về kiến trúc, nguyên lý và trade-offs của hai thuật toán **Token Bucket** và **Fixed Window Counter** trong hệ sinh thái Java.

---

## 1. Nguyên lý hoạt động và Phân tích kỹ thuật

### Thuật toán 1: Token Bucket (Thùng mã thông báo)

- **Nguyên lý:** Hệ thống duy trì một "thùng" chứa tối đa $N$ tokens (ở đây là 100). Định kỳ sau một khoảng thời gian (ví dụ: mỗi 0.6 giây cấp 1 token), một lượng token mới sẽ được nạp vào thùng cho đến khi đầy. Khi có request đến, hệ thống kiểm tra xem còn token không. Nếu còn, tiêu thụ 1 token và cho request đi qua. Nếu hết, trả về HTTP 429.
- **Triển khai trong Java:** \* Thường sử dụng thư viện **Bucket4j** (rất phổ biến và tối ưu cho Java) hoặc `RateLimiter` của **Guava**.
- Trong môi trường phân tán (Distributed Gateway), Bucket4j hỗ trợ kết hợp với **Redis** hoặc **Hazelcast** để lưu trữ trạng thái token một cách thread-safe thông qua các lệnh Atomic hoặc Lua Script.

### Thuật toán 2: Fixed Window Counter (Bộ đếm cửa sổ cố định)

- **Nguyên lý:** Hệ thống chia thời gian thành các "cửa sổ" cố định (ví dụ: từ 10:00:00 đến 10:01:00). Mỗi API Key sẽ có một bộ đếm (counter) gắn với cửa sổ hiện tại. Khi request đến, hệ thống tăng counter lên 1. Nếu counter $\le 100$, request được xử lý. Nếu vượt quá 100, từ chối cho đến khi bước sang cửa sổ tiếp theo (counter reset về 0).
- **Triển khai trong Java:**
- Đơn giản nhất là dùng `AtomicInteger` kết hợp với một scheduler để reset sau mỗi phút.
- Trong môi trường distributed, người ta thường dùng lệnh `INCR` và `EXPIRE` của **Redis** với key dạng `ratelimit:{apiKey}:{timestamp_minute}`.

---

## 2. Bảng so sánh Trade-offs (Ưu/Nhược điểm)

Dưới đây là bảng phân tích kiến trúc để bạn dễ dàng đưa ra quyết định cho SafePay:

| Tiêu chí                     | Token Bucket                                                                                                                              | Fixed Window Counter                                                                                                               |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| **Độ mượt của Traffic**      | **Rất tốt.** Định hình traffic mượt mà (Traffic Shaping), phân phối đều request theo thời gian.                                           | **Kém.** Traffic dễ bị cô đọng thành từng cụm ở đầu mỗi chu kỳ thời gian.                                                          |
| **Hiện tượng Burst Traffic** | **Có kiểm soát.** Cho phép burst tối đa bằng dung lượng thùng (100) nếu trước đó hệ thống nhàn rỗi, sau đó bắt buộc phải theo tốc độ nạp. | **Bị nghiêm trọng (Xem phân tích ở mục 3).** Có thể gây quá tải cục bộ cho backend.                                                |
| **Độ phức tạp bộ nhớ**       | Cao hơn một chút vì phải lưu cả số lượng token hiện tại và timestamp của lần cập nhật cuối cùng (`last_updated_time`).                    | Thấp. Chỉ cần lưu một cặp Key-Value (Counter và thời gian hết hạn TTL).                                                            |
| **Độ phức tạp triển khai**   | Phức tạp hơn nếu tự code. Tuy nhiên, nếu dùng thư viện như **Bucket4j** thì việc triển khai rất clean.                                    | Rất dễ triển khai, tốn ít công sức code và tối ưu hóa trên Redis cực kỳ đơn giản.                                                  |
| **Ứng dụng phù hợp**         | Rất phù hợp cho API Gateway của ứng dụng tài chính, bảo vệ các dịch vụ cốt lõi (Core Banking, Payment) khỏi bị shock tải đột ngột.        | Phù hợp cho các API tính năng phụ, ít quan trọng hoặc giới hạn theo ngày/tháng (ví dụ: xuất báo cáo tài chính tối đa 10 lần/ngày). |

---

## 3. Thuật toán nào bị hiện tượng "Burst Traffic" ở ranh giới thời gian?

> ⚠️ **Câu trả lời:** **Fixed Window Counter** chính là thuật toán có nguy cơ cao bị bùng nổ tải (Burst Traffic) gấp đôi cấu hình cho phép tại ranh giới thời gian (Window Boundary).

### Giải thích hiện tượng (The Window Border Problem):

Cấu hình của bạn là 100 requests/phút. Hãy tưởng tượng kịch bản "bị tấn công" hoặc "bị nghẽn cổ chai" như sau:

1. **Cửa sổ A (Phút thứ 1):** Từ giây thứ 0 đến giây thứ 59 không có request nào. Nhưng ở giây thứ **59**, client gửi liên tiếp **100 requests**. Counter đạt 100, hệ thống chấp nhận hoàn toàn.
2. **Cửa sổ B (Phút thứ 2):** Ngay sau đó 1 giây (bước sang giây thứ **60**), cửa sổ mới được thiết lập, counter reset về 0. Client tiếp tục gửi ngay **100 requests** nữa trong giây này. Counter lại lên 100, hệ thống vẫn chấp nhận.

**Hệ quả đối với SafePay:**
Về mặt lý thuyết, thuật toán tuân thủ đúng luật (100 req/phút A, và 100 req/phút B). Tuy nhiên, về mặt vật lý, hệ thống backend của bạn vừa phải hứng chịu **200 requests chỉ trong vòng 2 giây** (từ giây 59 đến giây 60). Điều này vi phạm nghiêm trọng mục đích ban đầu của Rate Limiting là bảo vệ hệ thống khỏi bị shock tải. Đối với hệ thống tài chính nhạy cảm, việc này có thể làm nghẽn kết nối DB hoặc gây chậm trễ (latency) cho các giao dịch thanh toán khác.

## 🎯 Khuyến nghị kiến trúc cho SafePay

Với tư cách là Principal Architect, tôi khuyến nghị bạn **chọn thuật toán Token Bucket (thông qua thư viện Bucket4j tích hợp với Redis)** cho API Gateway của SafePay vì các lý do sau:

1. **Bảo vệ Backend tuyệt đối:** Triệt tiêu hoàn toàn hiện tượng bùng nổ tải ở ranh giới thời gian của Fixed Window.
2. **Hỗ trợ Traffic tốt hơn:** Hệ thống tài chính cần sự ổn định và mượt mà. Token Bucket vừa cho phép khách hàng thực hiện một cụm giao dịch nhanh nếu họ chưa dùng (burst bằng dung lượng thùng), vừa ép họ phải "xếp hàng" theo tốc độ nạp token ngay sau đó. 2. Giải pháp thiết kế phân tán với Redis ở Bước 2.
   Chào bạn, bước chuyển dịch từ kiến trúc Single Node lên Distributed System (Hệ thống phân tán) là một cột mốc quan trọng, nhưng cũng đi kèm với bài toán đồng bộ trạng thái (State Synchronization) – một trong những thách thức kinh điển nhất của Cloud Infrastructure.

Với vai trò là một Cloud Infrastructure Engineer, tôi xin phân tích chi tiết lỗ hổng của giải pháp cũ và thiết lập bản thiết kế kiến trúc phân tán sử dụng Redis cho SafePay.

---

## 1. Phân tích rủi ro khi lưu trữ cục bộ (Local Memory) trong Hệ thống phân tán

Khi SafePay mở rộng ra 3 Node (Node A, Node B, Node C) sau một Load Balancer (ví dụ: Nginx hoặc AWS ALB), việc dùng `ConcurrentHashMap` hay `Caffeine Cache` cục bộ sẽ gây ra các rủi ro nghiêm trọng sau:

- **Sai lệch hạn mức (Rate Limit Inaccuracy):** Giả sử Load Balancer sử dụng thuật toán _Round-Robin_ để chia tải đều. Một khách hàng có hạn mức 100 requests/phút. Khi họ gửi 300 requests liên tục, Load Balancer chia đều cho 3 node, mỗi node nhận 100 requests. Lúc này, cả 3 node đều thấy client chưa vượt ngưỡng cục bộ của mình nên đều cho qua. Kết quả là client đã thực hiện thành công **300 requests/phút**, vượt gấp 3 lần cấu hình cho phép của SafePay.
- **Rủi ro từ cấu hình Load Balancer:** Nếu Load Balancer đổi cơ chế định tuyến (hoặc một node bị chết và hồi sinh), traffic của một API Key sẽ bị nhảy sang node khác. Trạng thái đếm ở node cũ hoàn toàn biến mất đối với node mới, khiến hệ thống mất dấu lịch sử giao dịch của client.
- **Lỗ hổng bảo mật (DDoS/Brute Force):** Kẻ tấn công có thể lợi dụng kịch bản này để phân tán request (bằng cách xoay vòng IP hoặc ép gọi vào các node khác nhau) để vượt qua bộ lọc, làm tê liệt hệ thống Core Banking phía sau.

---

## 2. Giải pháp Kiến trúc tập trung với Redis (Distributed Rate Limiting)

Để giải quyết triệt để, chúng ta phải tách biệt tầng xử lý (Stateless Spring Boot Nodes) và tầng lưu trữ trạng thái (Stateful Redis Cluster).

**Luồng đi của Request:**

1. Client gửi request đến **Load Balancer**.
2. Load Balancer phân phối request xuống một trong các node **Spring Boot**.
3. Spring Boot Node đóng vai trò là một "Interceptor". Thay vì tự đếm, nó sẽ gửi một truy vấn nhanh (gồm `API_Key` và `Weight`) qua mạng đến **Redis Cluster** tập trung.
4. Redis thực hiện tính toán (trừ token hoặc tăng counter) một cách tập trung và trả về kết quả (Allow hoặc Deny).
5. Nếu Redis trả về `Allow`, Spring Boot cho phép request đi tiếp vào Business Logic. Nếu `Deny`, trả về ngay **HTTP 429**.

---

## 3. Giải quyết bài toán Race Condition trên Redis

Trong môi trường phân tán cao độ của SafePay, kịch bản nhiều node Spring Boot cùng đọc/ghi một API Key tại một mili-giây (Concurrent Requests) xảy ra liên tục. Nếu sử dụng cơ chế đọc về Spring Boot rồi tính toán và ghi lại (Read-Modify-Write), hệ thống sẽ bị **Race Condition** khiến dữ liệu đếm bị sai (ví dụ: 2 request cùng đọc thấy còn 1 token, cả hai cùng trừ và hệ thống cho qua cả 2, dẫn đến âm token).

Dưới đây là 2 cơ chế tối ưu để giải quyết tận gốc vấn đề này:

### Cơ chế 1: Sử dụng Redis Lua Script (Khuyến nghị cho Token Bucket)

Redis bản chất là một hệ thống **Single-threaded** cho các lệnh thực thi dữ liệu. Bằng cách đóng gói toàn bộ logic kiểm tra và cập nhật Token Bucket vào một đoạn mã **Lua Script**, Redis sẽ thực thi đoạn script đó một cách **Atomic (Nguyên khối)**. Trong lúc script của Node A đang chạy, không một node nào khác (Node B, C) có thể can thiệp vào Key đó.

**Nguyên lý hoạt động của Lua Script cho Token Bucket:**

1. Mỗi khi có request, Spring Boot gọi Redis và thực thi một đoạn script Lua, truyền vào các tham số: `Key` (API Key), `Max_Capacity` (100), `Refill_Rate` (tốc độ nạp), và `Current_Timestamp` (thời gian hiện tại từ hệ thống).
2. **Bên trong Lua Script (chạy trên Redis):**

- Bước 1: Lấy dữ liệu cũ của Key gồm: `last_tokens` (số token còn lại lần trước) và `last_refreshed` (timestamp lần gọi trước).
- Bước 2: Tính toán số token được nạp thêm dựa trên khoảng cách thời gian: `delta_time = Current_Timestamp - last_refreshed`.
- Bước 3: `tokens = math.min(Max_Capacity, last_tokens + delta_time * Refill_Rate)`.
- Bước 4: Kiểm tra nếu `tokens >= 1`: Trừ đi 1, cập nhật lại `last_tokens = tokens - 1` và `last_refreshed = Current_Timestamp` xuống Redis, trả về `1` (Allow).
- Bước 5: Nếu `tokens < 1`: Giữ nguyên dữ liệu, trả về `0` (Deny/HTTP 429).

Nhờ thực thi Single-threaded, toàn bộ 5 bước trên được cam kết chạy mượt mà, không thể bị tranh chấp dữ liệu. Thư viện **Bucket4j** hỗ trợ cấu hình chạy bằng Lua Script trên Redis rất mượt mà qua các Driver như `Lettuce` hoặc `Jedis`.

### Cơ chế 2: Sử dụng Module Redis-Cell (Thuật toán GCRA)

Nếu bạn không muốn tự quản lý hay viết các đoạn mã Lua Script phức tạp, **Redis-Cell** là một giải pháp mang tính "Enterprise-grade". Đây là một module mở rộng của Redis viết bằng ngôn ngữ Rust, triển khai thuật toán **Generic Cell Rate Algorithm (GCRA)** – thuật toán cốt lõi được sử dụng trong các mạng viễn thông Asynchronous Transfer Mode (ATM) và được các Cloud Provider lớn như Heroku áp dụng cho bộ Rate Limiter của họ.

Redis-Cell cung cấp một lệnh Atomic duy nhất cực kỳ mạnh mẽ: `CL.THROTTLE`.

**Cách hoạt động trong Spring Boot:**
Node Spring Boot chỉ cần bắn duy nhất một lệnh xuống Redis:

```bash
CL.THROTTLE ratelimit:{apiKey} 99 100 60 1

```

_Ý nghĩa tham số:_

- `ratelimit:{apiKey}`: Key định danh khách hàng.
- `99`: Max capacity là 100 (Redis-cell tính từ số 0, nên 99 nghĩa là 100).
- `100 60`: Nạp 100 tokens trong vòng 60 giây.
- `1`: Request này tiêu thụ 1 token (mặc định).

**Kết quả trả về từ Redis-Cell:**
Redis-cell sẽ tính toán ngay lập tức và trả về một mảng gồm 5 số nguyên:

1. `0` hoặc `1`: `0` là được phép (Allowed), `1` là bị từ chối (Limited).
2. Tổng số token tối đa của cấu hình (100).
3. Số token còn lại trong thùng hiện tại.
4. Thời gian (giây) client phải chờ cho đến khi có token tiếp theo (nếu bị block).
5. Thời gian (giây) để thùng được nạp đầy hoàn toàn trở lại.

**Ưu điểm của Redis-Cell:** Do được viết bằng Rust và biên dịch native, hiệu năng của nó cực kỳ cao, tiết kiệm tài nguyên hơn so với việc Redis phải phân tích (parse) script Lua liên tục, đồng thời triệt tiêu hoàn toàn Race Condition nhờ cơ chế xử lý nội tại của module.

### 🛠️ Đánh giá từ Cloud Infrastructure Engineer:

Đối với **SafePay**, tôi khuyến nghị bạn đi theo hướng **Bucket4j + Redis (thông qua Lua Script)** nếu bạn muốn sử dụng dịch vụ Managed Redis tiêu chuẩn (như AWS ElastiCache hay Azure Cache for Redis), vì các dịch vụ đám mây này thường khóa không cho cài module ngoài như Redis-Cell. Nếu bạn tự vận hành Redis Cluster trên EC2/Kubernetes, **Redis-Cell** sẽ là một lựa chọn tuyệt vời giúp code Spring Boot gọn gàng và đạt hiệu năng tối đa. 3. Mã nguồn Java tối ưu tích hợp Redis và logic xử lý ngoại lệ hoàn chỉnh ở Bước 3.
Chào bạn, với tư cách là một Senior Java Developer kiêm Chuyên gia bảo mật hệ thống, tôi sẽ cùng bạn thiết kế và triển khai một giải pháp **Rate Limiter phân tán cấp độ Production** cho SafePay.

Chúng ta sẽ sử dụng thuật toán **Token Bucket** triển khai qua **Redis Lua Script** để đảm bảo tính nguyên tử ($Atomicity$). Để bảo vệ dòng tiền và trải nghiệm người dùng của SafePay, chúng ta sẽ áp dụng chiến lược phòng thủ **Fail-Open (Kèm giới hạn cục bộ bằng Resilience4j/Caffeine hoặc một bộ đếm backup)** khi Redis sập, đảm bảo hệ thống duy trì tính sẵn sàng cao ($High\ Availability$).

---

## 🧠 Phân tích từng bước (Chain of Thought - CoT)

1. **Thiết kế cấu trúc dữ liệu trên Redis:** Một Token Bucket cần lưu trữ 2 thông tin chính dưới dạng một Hash Key trên Redis: `tokens` (số lượng token hiện tại) và `last_updated` (timestamp của lần yêu cầu cuối cùng tính bằng mili giây).
2. **Đảm bảo tính Nguyên tử (Atomicity):**
   Việc tính toán lượng token được nạp thêm ($refill$) và trừ token phải diễn ra hoàn toàn bên trong một **Redis Lua Script**. Do Redis xử lý đơn luồng, script này sẽ khóa Key đó lại trong suốt quá trình chạy, triệt tiêu hoàn toàn hiện tượng _Race Condition_.
3. **An toàn số học (Numerical Safety):**
   Trong Lua Script và Java, chúng ta sẽ sử dụng kiểu dữ liệu số nguyên dài (`long`/`math.floor`) hoặc tính toán chính xác để tránh sai số dấu phẩy động (floating-point errors) khi tính toán số lượng token phục hồi theo thời gian.
4. **Thiết kế tầng phòng thủ (Fault-tolerance - Fail-Open với Resilience):**
   Khi kết nối đến Redis bị gián đoạn (`QueryTimeoutException`, `RedisConnectionFailureException`), nếu ta chặn request (Fail-Closed) thì SafePay sẽ bị sập toàn diện. Do đó ta chọn giải pháp **Fail-Open**: Cho phép request đi qua nhưng sẽ định tuyến qua một **Local Rate Limiter** (ở đây tôi dùng một `ConcurrentHashMap` chứa bộ đếm đơn giản hoặc có thể mở rộng với `Resilience4j`) làm chốt chặn sơ cua tại local memory để tránh backend bị DDoS thẳng cánh khi Redis die.
5. **Logging & Security Auditing:** Dùng `@Slf4j` ghi log ở cấp độ `WARN` khi client bị chặn (HTTP 429) kèm API Key để đội SOC (Security Operations Center) có thể phát hiện dấu hiệu dò quét/tấn công. Ghi log `ERROR` kèm stacktrace khi Redis sập để kích hoạt cảnh báo hệ thống (PagerDuty/Telegram Alert).

---

## 🛠️ Triển khai mã nguồn Java Spring Boot

### 1. File Lua Script: `rate_limiter.lua`

Bạn hãy đặt file này trong thư mục `src/main/resources/scripts/rate_limiter.lua`.

```lua
-- KEYS[1]: Redis Hash Key đại diện cho API Key (ví dụ: ratelimit:apikey_123)
-- ARGV[1]: Max Capacity (Ví dụ: 100)
-- ARGV[2]: Refill Rate per millisecond (Ví dụ: 100 tokens / 60000ms = 0.001666)
-- ARGV[3]: Current Timestamp in ms
-- ARGV[4]: Requested Tokens (Mặc định là 1)

local key = KEYS[1]
local max_capacity = tonumber(ARGV[1])
local refill_rate = tonumber(ARGV[2])
local now = tonumber(ARGV[3])
local requested = tonumber(ARGV[4])

-- Đọc trạng thái hiện tại từ Redis Hash
local rate_limit_info = redis.call("HMGET", key, "tokens", "last_updated")
local local_tokens = tonumber(rate_limit_info[1])
local last_updated = tonumber(rate_limit_info[2])

if local_tokens == nil or last_updated == nil then
    -- Nếu Key chưa tồn tại, khởi tạo thùng đầy token
    local_tokens = max_capacity
    last_updated = now
else
    -- Tính toán số token được nạp thêm theo thời gian trôi qua
    local elapsed = now - last_updated
    if elapsed > 0 then
        local tokens_to_add = elapsed * refill_rate
        local_tokens = math.min(max_capacity, local_tokens + tokens_to_add)
        last_updated = now
    end
end

-- Kiểm tra xem có đủ token cho request hiện tại không
if local_tokens >= requested then
    local_tokens = local_tokens - requested
    -- Cập nhật lại vào Redis Hash và đặt TTL (ví dụ 2 phút để dọn dẹp bộ nhớ)
    redis.call("HMSET", key, "tokens", local_tokens, "last_updated", last_updated)
    redis.call("EXPIRE", key, 120)
    return 1 -- Thừa nhận cho phép (Allowed)
else
    -- Không đủ token, vẫn cập nhật lại lượng token đã được hồi phục tự động vào Redis
    redis.call("HMSET", key, "tokens", local_tokens, "last_updated", last_updated)
    return 0 -- Bị từ chối (Blocked)
end

```

### 2. Class Cấu hình Redis Component và Tầng Phòng Thủ

```java
package com.safepay.gateway.limiter;

import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.io.ClassPathResource;
import org.springframework.data.redis.core.StringRedisTemplate;
import org.springframework.data.redis.core.script.DefaultRedisScript;
import org.springframework.data.redis.core.script.RedisScript;
import org.springframework.stereotype.Component;

import javax.annotation.PostConstruct;
import java.math.BigDecimal;
import java.math.RoundingMode;
import java.util.Collections;
import java.util.List;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.atomic.AtomicInteger;

@Slf4j
@Configuration
public class RateLimiterConfig {

    @Bean
    public RedisScript<Long> rateLimitLuaScript() {
        DefaultRedisScript<Long> script = new DefaultRedisScript<>();
        script.setLocation(new ClassPathResource("scripts/rate_limiter.lua"));
        script.setResultType(Long.class);
        return script;
    }
}

@Slf4j
@Component
@RequiredArgsConstructor
public class DistributedRateLimiter {

    private final StringRedisTemplate stringRedisTemplate;
    private final RedisScript<Long> rateLimitLuaScript;

    // Cấu hình cứng theo bài toán SafePay: 100 req / 1 phút
    private static final long MAX_CAPACITY = 100L;
    private static final long TIME_WINDOW_MS = 60000L; // 1 phút = 60,000 ms

    // Sử dụng BigDecimal để tính toán tốc độ nạp chính xác an toàn (Tokens mỗi mili-giây)
    private static final String REFILL_RATE_PER_MS = BigDecimal.valueOf(MAX_CAPACITY)
            .divide(BigDecimal.valueOf(TIME_WINDOW_MS), 8, RoundingMode.HALF_UP)
            .toString();

    // Khối cấu hình phòng thủ: Bộ đếm dự phòng cục bộ phòng khi Redis sập (Local Fallback Limiter)
    // Cấu trúc: API_Key -> [Timestamp cửa sổ hiện tại, Bộ đếm]
    private final ConcurrentHashMap<String, LocalCounter> fallbackCache = new ConcurrentHashMap<>();
    private static final long LOCAL_WINDOW_MS = 60000L;
    private static final int LOCAL_MAX_LIMIT = 150; // Cho phép nới lỏng một chút khi ở chế độ fallback khẩn cấp

    public boolean isAllowed(String apiKey) {
        String redisKey = "ratelimit:" + apiKey;
        long currentTimestamp = System.currentTimeMillis();

        try {
            // Chuẩn bị tham số cho Lua Script
            List<String> keys = Collections.singletonList(redisKey);
            Object[] args = new Object[]{
                    String.valueOf(MAX_CAPACITY),
                    REFILL_RATE_PER_MS,
                    String.valueOf(currentTimestamp),
                    "1" // Số token tiêu thụ cho mỗi request
            };

            // Thực thi Atomic Lua Script trên Redis Cluster
            Long result = stringRedisTemplate.execute(rateLimitLuaScript, keys, args);

            if (result != null && result == 1L) {
                return true;
            } else {
                log.warn("[RATE LIMIT BLOCKED] API Key: {} exceeded quota (100 req/min). Action: HTTP 429 Returned.", apiKey);
                return false;
            }

        } catch (Exception ex) {
            // KÍCH HOẠT KIẾN TRÚC PHÒNG THỦ (FAULT-TOLERANCE)
            log.error("[RATE LIMITER ERROR] Redis failure detected! Activating Local Fallback for API Key: {}. Error: {}",
                    apiKey, ex.getMessage(), ex);

            return executeLocalFallback(apiKey, currentTimestamp);
        }
    }

    /**
     * Cơ chế Fallback an toàn (Fail-Open có kiểm soát bằng Local Fixed Window)
     * Đảm bảo hệ thống tài chính không bị nghẽn 500 nếu hạ tầng mạng của Redis có sự cố.
     */
    private boolean executeLocalFallback(String apiKey, long currentTimestamp) {
        long currentWindow = currentTimestamp / LOCAL_WINDOW_MS;

        LocalCounter counter = fallbackCache.compute(apiKey, (key, oldCounter) -> {
            if (oldCounter == null || oldCounter.getWindow() != currentWindow) {
                return new LocalCounter(currentWindow, new AtomicInteger(1));
            } else {
                oldCounter.getCounter().incrementAndGet();
                return oldCounter;
            }
        });

        if (counter.getCounter().get() <= LOCAL_MAX_LIMIT) {
            log.info("[RATE LIMIT FALLBACK ALLOWED] Local evaluation passed for Key: {}. Current local count: {}",
                    apiKey, counter.getCounter().get());
            return true;
        } else {
            log.warn("[RATE LIMIT FALLBACK BLOCKED] Local threshold reached for Key: {} under Redis outage condition!", apiKey);
            return false;
        }
    }

    // Class nội bộ lưu trữ bộ đếm fallback thread-safe
    @RequiredArgsConstructor
    private static class LocalCounter {
        private final long window;
        private final AtomicInteger counter;

        public long getWindow() { return window; }
        public AtomicInteger getCounter() { return counter; }
    }
}

```

### 3. Tích hợp Spring Web Filter để trả về HTTP Status 429

```java
package com.safepay.gateway.filter;

import com.safepay.gateway.limiter.DistributedRateLimiter;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.springframework.core.annotation.Order;
import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.stereotype.Component;

import javax.servlet.*;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import java.io.IOException;

@Slf4j
@Component
@Order(1) // Đảm bảo Filter này chạy đầu tiên ở tầng Gateway để chặn sớm traffic độc hại
@RequiredArgsConstructor
public class RateLimiterFilter implements Filter {

    private final DistributedRateLimiter rateLimiter;

    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException {

        HttpServletRequest httpRequest = (HttpServletRequest) request;
        HttpServletResponse httpResponse = (HttpServletResponse) response;

        // Giả định API Key được truyền thông qua HTTP Header "X-SafePay-API-Key"
        String apiKey = httpRequest.getHeader("X-SafePay-API-Key");

        if (apiKey == null || apiKey.trim().isEmpty()) {
            // Chặn đứng các request nặc danh không có API Key
            httpResponse.setStatus(HttpStatus.UNAUTHORIZED.value());
            httpResponse.setContentType(MediaType.APPLICATION_JSON_VALUE);
            httpResponse.getWriter().write("{\"error\": \"Missing X-SafePay-API-Key header\"}");
            return;
        }

        // Kiểm tra Rate Limit qua cấu trúc phân tán
        boolean allowed = rateLimiter.isAllowed(apiKey);

        if (!allowed) {
            // Thực thi đúng ràng buộc cứng: Trả về HTTP 429 khi bị block
            httpResponse.setStatus(HttpStatus.TOO_MANY_REQUESTS.value()); // HTTP 429
            httpResponse.setContentType(MediaType.APPLICATION_JSON_VALUE);
            // Thiết kế chuẩn REST cung cấp thêm header Retry-After (ví dụ khuyên gọi lại sau 60s)
            httpResponse.setHeader("Retry-After", "60");
            httpResponse.getWriter().write("{\"error\": \"Too Many Requests. SafePay rate limit exceeded. Please retry after 1 minute.\"}");
            return;
        }

        // Hợp lệ, cho phép request đi tiếp vào lõi xử lý thanh toán
        chain.doFilter(request, response);
    }

    @Override
    public void init(FilterConfig filterConfig) throws ServletException {}

    @Override
    public void destroy() {}
}

```

---

## 🔒 Đánh giá Bảo mật & Kiến trúc từ Chuyên gia

1. **Hiệu năng thực thi cao:** Toàn bộ việc xử lý của Lua script diễn ra trên RAM của Redis với độ trễ cực thấp (thường $< 2\text{ms}$).
2. **Kháng độc lập Race Condition:** Nhờ sử dụng lệnh `HMSET` và logic so sánh nằm trọn gói trong Lua Script, dù có 1,000 request đồng thời gọi tới cùng một API Key trên 3 node Spring Boot, Redis vẫn sẽ xếp hàng xử lý tuần tự và chính xác tuyệt đối.
3. **An toàn trước các cuộc tấn công từ chối dịch vụ (DDoS) hạ tầng:** Khi Redis gặp sự cố, kiến trúc `executeLocalFallback` ngăn chặn hoàn toàn việc Gateway ném ra mã lỗi `500 Internal Server Error` (vốn là miếng mồi ngon khiến kẻ tấn công biết hệ thống đang tổn thương). Thay vào đó, nó âm thầm chuyển hướng tự vệ, dùng bộ đếm bộ nhớ trong của chính node đó chặn đứng dòng traffic vượt ngưỡng `150 req/min`.
