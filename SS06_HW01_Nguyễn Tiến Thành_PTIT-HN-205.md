## BÀI 1: Thực hành Tối ưu hóa Lưu trữ Giỏ hàng (What-if Scenario & Multiple Options)

### 1. Phân tích bối cảnh và lý do cần thiết kế prompt đa chiều:

* **Bối cảnh bài toán:** Giỏ hàng là tính năng có tần suất tương tác (I/O) liên tục nhưng dữ liệu mang tính chất tạm
  thời. Việc ép hệ thống ghi trực tiếp xuống ổ cứng qua cơ sở dữ liệu quan hệ (SQL) truyền thống với mỗi lượt click "
  Thêm vào giỏ" sẽ tạo ra thắt nút cổ chai (Bottleneck) về kết nối, gây nghẽn RAM/CPU và trực tiếp kéo tụt trải nghiệm
  người dùng.
* **Lý do cần prompt đa chiều:** Nếu dùng prompt thô và hỏi giải pháp một cách phiến diện, AI thường chỉ đưa ra một công
  nghệ phân mảnh (như khuyên dùng Redis thuần) mà bỏ qua tính bền vững của dữ liệu. Việc tích hợp **Multiple Options**
  giúp chúng ta bao quát mọi tầng lưu trữ (Client, In-memory, Database). Phần phân tích **Trade-offs** cung cấp các
  thông số định lượng để chọn công nghệ phù hợp với hạ tầng hiện có. Cuối cùng, kịch bản **What-if Scenario** đóng vai
  trò là "người gác cổng" dự phòng rủi ro, ép AI phải cấu hình cơ chế phục hồi dữ liệu khi sập nguồn, đảm bảo tính sẵn
  sàng cao (High Availability) cho hệ thống SpeedyCart.

---

### 2. Nội dung Prompt tối ưu thiết kế (Áp dụng khung 5 thành phần cốt lõi):

> "Hãy đóng vai trò là một Kiến trúc sư hệ thống cao cấp (Senior System Architect). Hệ thống thương mại điện tử
> SpeedyCart của chúng tôi đang gặp hiện tượng tăng độ trễ trang web và nghẽn kết nối do giỏ hàng tạm thời của khách hàng
> có tần suất đọc/ghi quá lớn lên cơ sở dữ liệu quan hệ (SQL) truyền thống.
>
> Nhiệm vụ của bạn là tư vấn giải pháp tối ưu hóa hạ tầng lưu trữ giỏ hàng qua các chặng sau:
> 1. (Multiple Options): Đề xuất và phân tích 3 phương án công nghệ lưu trữ phổ biến: SQL Database truyền thống,
     In-memory Redis Cache, và Client-side Session/Cookie.
> 2. (Trade-offs): Lập một bảng so sánh chi tiết 3 phương án trên theo đúng 4 tiêu chí: Tốc độ đọc/ghi, Tính đồng nhất
     dữ liệu (Consistency), Khả năng chịu lỗi/mất mát dữ liệu (Fault Tolerance), và Độ phức tạp khi triển khai.
> 3. (What-if Scenario): Hãy phân tích giả định kịch bản khẩn cấp: 'Chuyện gì xảy ra nếu cụm máy chủ Redis đột ngột bị
     crash hoặc mất nguồn điện hoàn toàn?'. Hãy đề xuất giải pháp xử lý kết hợp cơ chế Persistence (RDB/AOF) của Redis
     và cơ chế Fallback đồng bộ xuống SQL để đảm bảo giỏ hàng của khách không bị bốc hơi.
> 4. (Implementation): Cung cấp đoạn mã cấu hình kết nối Redis (Sử dụng RedisTemplate) bằng Java Spring Boot an toàn,
     phân tách rõ ràng cấu trúc kết nối.
>
> Ràng buộc: Sử dụng Spring Boot 3.x, code sạch, có comment tiếng Việt chi tiết. Định dạng đầu ra scannable, phân tách
> các phần rõ ràng."

---

### 3. Minh chứng lịch sử trò chuyện chạy thực tế (Text Block):

```text
[BẠN]:
(Đã gửi toàn bộ nội dung câu Prompt tối ưu ở trên)

[AI]:
Chào bạn, với vai trò là Senior System Architect cho dự án SpeedyCart, tôi đã phân tích toàn diện kiến trúc lưu trữ giỏ hàng và xin đưa ra giải pháp xử lý chịu tải cao như sau:

PHẦN 1 & 2: ĐỀ XUẤT PHƯƠNG ÁN & BẢNG ĐÁNH ĐỔI KIẾN TRÚC (TRADE-OFFS)

| Tiêu chí so sánh | Phương án 1: SQL Database | Phương án 2: In-memory Redis Cache | Phương án 3: Client Session/Cookie |
| :--- | :--- | :--- | :--- |
| **Tốc độ đọc/ghi** | Chậm (Do vướng I/O đọc ghi đĩa và cơ chế khóa bản ghi). | Cực kỳ nhanh (Tốc độ hằng số O(1), xử lý trực tiếp trên RAM). | Nhanh (Xử lý trực tiếp tại trình duyệt của người dùng). |
| **Tính đồng nhất dữ liệu** | Tuyệt đối (Tuân thủ chặt chẽ tính chất ACID). | Đồng nhất cuối cùng (Eventual Consistency nếu dùng async-write). | Kém (Dễ bị lệch nếu người dùng đổi thiết bị hoặc xóa cache). |
| **Khả năng chịu lỗi** | Xuất sắc (Dữ liệu không mất trừ khi hỏng ổ cứng vật lý). | Khá - Tốt (Phụ thuộc vào cấu hình lưu vết RDB/AOF lên đĩa). | Kém (Mất giỏ hàng nếu xóa cookie hoặc hết hạn session). |
| **Độ phức tạp triển khai** | Rất thấp (Tận dụng hạ tầng DB có sẵn của dự án). | Trung bình (Cần cài đặt, quản lý và cấu hình cụm Redis). | Thấp (Xử lý lưu trữ bằng JS hoặc lưu session mã hóa). |

---

PHẦN 3: PHÂN TÍCH GIẢ ĐỊNH (WHAT-IF SCENARIO) & CƠ CHẾ DỰ PHÒNG CHỊU LỖI

Kịch bản giả định: Cụm máy chủ Redis đột ngột sập nguồn hoặc crash:
- Hậu quả: Toàn bộ dữ liệu giỏ hàng lưu tạm thời trên RAM sẽ biến mất ngay lập tức nếu không cấu hình cơ chế ghi vết cứng.
- Giải pháp bảo vệ dữ liệu 2 lớp (Lớp lõi Redis + Lớp Fallback SQL):

1. Cấu hình cơ chế Persistence trên chính Redis (File redis.conf):
   + Sử dụng AOF (Append Only File) với cấu hình `appendfsync everysec`: Redis sẽ ghi lại mọi lệnh ghi vào file nhật ký sau mỗi giây. Nếu sập, chúng ta chỉ mất tối đa 1 giây dữ liệu.
   + Kết hợp RDB (Redis Database Snapshot): Tạo bản sao lưu định kỳ (ví dụ sau mỗi 5 phút) để khôi phục nhanh khi hệ thống khởi động lại.

2. Thiết kế cơ chế Fallback thông minh ở tầng Java Application (Write-Behind Cache):
   + Luồng chính: Khi khách hàng thao tác, hệ thống ghi vào Redis để lấy tốc độ phản hồi < 2ms.
   + Đồng bộ ngầm (Asynchronous Sync): Sử dụng Spring Scheduler hoặc Message Queue để gom dữ liệu giỏ hàng từ Redis viết xuống SQL Database định kỳ sau mỗi 5-10 phút.
   + Cơ chế đánh chặn lỗi (Fallback-Catch): Trong code Java, bọc khối lệnh thao tác với Redis vào `try-catch`. Nếu bắt được ngoại lệ kết nối Redis bị sập (RedisConnectionFailureException), hệ thống tự động chuyển hướng (Fallback) đọc/ghi trực tiếp xuống bảng SQL tạm thời. Chấp nhận hệ thống chạy chậm hơn một chút tại thời điểm đó nhưng giỏ hàng của khách hàng được bảo toàn 100%.

---

PHẦN 4: MÃ NGUỒN CẤU HÌNH REDISTEMPLATE TRONG SPRING BOOT 3.X

Tạo file cấu hình tại đường dẫn: `src/main/java/com/speedycart/config/RedisConfig.java`

import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.connection.lettuce.LettuceConnectionFactory;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.serializer.GenericJackson2JsonRedisSerializer;
import org.springframework.data.redis.serializer.StringRedisSerializer;

@Configuration
public class RedisConfig {

    /**
     * Khởi tạo Kết nối Factory sử dụng thư viện Lettuce tối ưu hóa kết nối đa luồng
     */
    @Bean
    public RedisConnectionFactory redisConnectionFactory() {
        // Cấu hình mặc định kết nối tới localhost:6379 (Có thể đưa vào application.properties)
        return new LettuceConnectionFactory("127.0.0.1", 6379);
    }

    /**
     * Cấu hình RedisTemplate an toàn để thao tác dữ liệu Giỏ hàng dạng JSON
     */
    @Bean
    public RedisTemplate<String, Object> redisTemplate(RedisConnectionFactory connectionFactory) {
        RedisTemplate<String, Object> template = new RedisTemplate<>();
        template.setConnectionFactory(connectionFactory);

        // BẢO MẬT & ĐỊNH DẠNG: Sử dụng StringRedisSerializer cho Key để tránh ký tự lạ tự sinh của Java
        template.setKeySerializer(new StringRedisSerializer());
        template.setHashKeySerializer(new StringRedisSerializer());

        // Định dạng cấu trúc Value dưới dạng JSON string để dễ dàng đọc hiểu và mapping dữ liệu Object Giỏ hàng
        template.setValueSerializer(new GenericJackson2JsonRedisSerializer());
        template.setHashValueSerializer(new GenericJackson2JsonRedisSerializer());

        template.afterPropertiesSet();
        return template;
    }
}