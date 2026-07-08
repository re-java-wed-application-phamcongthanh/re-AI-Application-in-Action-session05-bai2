# BÀI TẬP SESSION 05 - BÀI 2: TỐI ƯU PROMPT (KỸ THUẬT MULTIPLE OPTIONS, TRADE-OFFS VÀ PHÂN TÍCH GIẢ ĐỊNH)

**Thông tin sinh viên:**
- **Họ và tên:** Phạm Công Thanh
- **Mã sinh viên:** N24DTCN079
- **Lớp:** Đảm bảo chất lượng phần mềm - PTIT

---

## 1. Nội dung Prompt sau khi tối ưu

Dưới đây là prompt tối ưu tích hợp cả 3 kỹ thuật: **Multiple Options**, **Trade-offs** và **Phân tích giả định (What-if Scenario)** để tìm ra giải pháp kiến trúc gửi 1 triệu thông báo bất đồng bộ chịu tải tốt nhất:

```text
Hãy đóng vai trò là một Kiến trúc sư Giải pháp Phần mềm (Solutions Architect) giàu kinh nghiệm. Nhiệm vụ của bạn là tư vấn thiết kế hệ thống gửi thông báo (email & SMS) bất đồng bộ cho 1 triệu người dùng khi có sự kiện khuyến mãi trong dự án Spring Boot, thay thế cho cơ chế đồng bộ đang bị nghẽn (Timeout).

Yêu cầu thực hiện chi tiết:
1. Đề xuất ít nhất 3 phương án kiến trúc bất đồng bộ (Multiple Options) có thể áp dụng trong dự án Spring Boot (ví dụ: dùng @Async tích hợp sẵn, dùng Message Queue như RabbitMQ/Kafka, hoặc dùng mô hình CSDL làm hàng đợi - Database Queue kết hợp Spring Scheduler).
2. Lập bảng so sánh đánh giá chi tiết (Trade-offs) các phương án trên theo các tiêu chí: Độ phức tạp triển khai, Tính tin cậy (reliability/không mất dữ liệu khi sập nguồn), Khả năng mở rộng (scalability), và Khả năng chịu lỗi/chế độ thử lại (fault tolerance & retry mechanism).
3. Thực hiện Phân tích giả định (What-if Scenario) để đánh giá rủi ro khi có sự cố xảy ra:
   - "Giả sử hệ thống gửi email của đối tác bên thứ ba (ví dụ: SendGrid) bị sập hoặc từ chối kết nối trong vòng 1 giờ đúng vào thời điểm diễn ra chiến dịch gửi 1 triệu email. Phương án nào sẽ giúp hệ thống sống sót, chống tràn bộ nhớ và có khả năng phục hồi/gửi lại tin nhắn tốt nhất?"
4. Đề xuất giải pháp tối ưu nhất và cung cấp mã nguồn Java/Spring Boot minh họa hoàn chỉnh cho giải pháp đó (định dạng khối code markdown có kèm chú thích tiếng Việt).
```

---

## 2. Phản hồi của AI sau khi chạy Prompt tối ưu

Chào bạn, với vai trò Kiến trúc sư Giải pháp Phần mềm, tôi xin gửi bạn phân tích kiến trúc gửi thông báo chịu tải cao cho 1 triệu người dùng dưới đây.

### 2.1 Đề xuất 3 phương án kiến trúc (Multiple Options)

- **Phương án 1: Sử dụng `@Async` của Spring Boot (Thread Pool trong bộ nhớ)**
  - *Mô tả:* Sử dụng annotation `@Async` đi kèm cấu hình `ThreadPoolTaskExecutor`. Khi có yêu cầu, một luồng (thread) mới từ thread pool sẽ được phân phối để xử lý việc gửi email trong nền. Các công việc chờ xử lý được đưa vào một hàng đợi nằm trong bộ nhớ RAM (`LinkedBlockingQueue`).
  
- **Phương án 2: Sử dụng Message Queue (RabbitMQ hoặc Apache Kafka)**
  - *Mô tả:* Áp dụng kiến trúc hướng sự kiện (Event-Driven). Khi có sự kiện gửi thông báo, ứng dụng chính (Producer) đẩy tin nhắn vào hàng đợi của RabbitMQ/Kafka. Các dịch vụ xử lý nền (Consumers/Workers) sẽ lấy tin nhắn từ hàng đợi này và gọi dịch vụ bên thứ ba để gửi đi.
  
- **Phương án 3: Sử dụng Database Queue (Database Outbox Pattern) kết hợp Scheduler**
  - *Mô tả:* Khi cần gửi thông báo, thông tin tác vụ sẽ được lưu vào một bảng trong Cơ sở dữ liệu (ví dụ: bảng `notification_jobs` với trạng thái `PENDING`). Một tiến trình lập lịch chạy ngầm (`Spring Scheduler` hoặc `Quartz`) sẽ quét bảng này theo chu kỳ để tìm các bản ghi `PENDING`, tiến hành gửi và cập nhật trạng thái sang `SUCCESS` hoặc `FAILED`.

---

### 2.2 Bảng so sánh ưu/nhược điểm (Trade-offs)

| Tiêu chí so sánh | Phương án 1: Spring `@Async` | Phương án 2: Message Queue | Phương án 3: Database Queue & Scheduler |
| :--- | :--- | :--- | :--- |
| **Độ phức tạp triển khai** | **Thấp nhất:** Cấu hình đơn giản bằng code Java, không cần cài đặt thêm hạ tầng ngoài. | **Cao:** Cần cài đặt, vận hành và quản lý cluster RabbitMQ/Kafka bên ngoài. | **Trung bình:** Cần thiết kế bảng cơ sở dữ liệu và cấu hình lập lịch ngầm. |
| **Tính tin cậy (Không mất dữ liệu)** | **Rất thấp:** Nếu ứng dụng bị restart hoặc sập nguồn, toàn bộ tin nhắn đang chờ trong hàng đợi RAM sẽ bị mất sạch. | **Rất cao:** Tin nhắn được lưu xuống đĩa cứng (persistent) của RabbitMQ/Kafka, đảm bảo không mất dữ liệu ngay cả khi ứng dụng crash. | **Rất cao:** Trạng thái lưu trữ vĩnh viễn trong CSDL quan hệ (ACID), an toàn tuyệt đối. |
| **Khả năng mở rộng (Scalability)** | **Thấp:** Bị giới hạn bởi tài nguyên CPU/RAM của một máy chủ duy nhất chạy ứng dụng. | **Cực cao:** Có thể dễ dàng scale ngang bằng cách tăng thêm số lượng Worker Consumers để tiêu thụ tin nhắn nhanh hơn. | **Trung bình:** Bị nghẽn cổ chai (bottleneck) ở CSDL nếu tần suất đọc ghi quá lớn (1 triệu bản ghi). |
| **Chịu lỗi & Retry** | **Hạn chế:** Phải tự viết logic retry phức tạp bằng code, không có hàng đợi thư chết (Dead Letter Queue). | **Mạnh mẽ:** Hỗ trợ sẵn các cơ chế Retry, Ack/Nack, và Dead Letter Exchange (DLX) để cô lập các tin nhắn lỗi. | **Tốt:** Dễ dàng lưu số lần thử lại (`retry_count`) và cập nhật trạng thái lỗi để quét lại sau. |

---

### 2.3 Phân tích giả định (What-if Scenario): Đối tác thứ ba sập trong 1 giờ
Khi SendGrid sập trong 1 giờ giữa lúc chiến dịch gửi 1 triệu email đang chạy:
- **Phương án 1 (`@Async`):** **THẤT BẠI HOÀN TOÀN.** 1 triệu tác vụ gửi email thất bại liên tục sẽ nhanh chóng làm tràn bộ nhớ RAM (OutOfMemoryError) do hàng đợi lưu trữ trong RAM phình to. Nếu khởi động lại server để giải phóng RAM, toàn bộ số email chưa gửi sẽ biến mất vĩnh viễn.
- **Phương án 2 (Message Queue):** **SỐNG SÓT XUẤT SẮC.** Khi đối tác sập, Worker cố gắng gửi và thất bại, nó sẽ gửi tin nhắn vào Dead Letter Queue (DLQ) hoặc giữ nguyên trạng thái chưa xác nhận (unacknowledged) trong Queue. Hàng đợi sẽ tạm thời tích lũy tin nhắn trên đĩa cứng an toàn. Khi SendGrid hoạt động trở lại, Worker tiếp tục xử lý bình thường mà không mất một email nào và không làm tràn RAM của ứng dụng.
- **Phương án 3 (Database Queue):** **SỐNG SÓT TỐT.** Các tác vụ gửi lỗi sẽ được lưu trạng thái là `FAILED` hoặc giữ nguyên `PENDING` kèm số lần thử lại. Tuy nhiên, việc quét liên tục 1 triệu bản ghi lỗi trong CSDL suốt 1 giờ có thể gây quá tải I/O ổ cứng và khóa bảng CSDL (database locking).

**=> Kết luận:** **Phương án 2 (Message Queue - RabbitMQ/Kafka)** là giải pháp tối ưu nhất cho hệ thống 1 triệu người dùng.

---

### 2.4 Mã nguồn Spring Boot minh họa tối ưu (Sử dụng RabbitMQ)

Dưới đây là mã nguồn minh họa cho giải pháp gửi email bất đồng bộ sử dụng **RabbitMQ** đảm bảo chịu tải cao và an toàn:

#### 1. Lớp Cấu hình RabbitMQ (`RabbitMQConfig.java`):
```java
package session5.bai2;

import org.springframework.amqp.core.Binding;
import org.springframework.amqp.core.BindingBuilder;
import org.springframework.amqp.core.Queue;
import org.springframework.amqp.core.TopicExchange;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

@Configuration
public class RabbitMQConfig {

    public static final String NOTIFICATION_EXCHANGE = "notification-exchange";
    public static final String EMAIL_QUEUE = "email-notification-queue";
    public static final String EMAIL_ROUTING_KEY = "notification.email";

    @Bean
    public TopicExchange notificationExchange() {
        return new TopicExchange(NOTIFICATION_EXCHANGE);
    }

    @Bean
    public Queue emailQueue() {
        // Cấu hình Queue bền vững (durable = true) để không mất dữ liệu khi RabbitMQ bị restart
        return new Queue(EMAIL_QUEUE, true);
    }

    @Bean
    public Binding bindingEmailQueue(Queue emailQueue, TopicExchange notificationExchange) {
        return BindingBuilder.bind(emailQueue).to(notificationExchange).with(EMAIL_ROUTING_KEY);
    }
}
```

#### 2. Dịch vụ gửi tin nhắn Producer (`NotificationProducer.java`):
```java
package session5.bai2;

import org.springframework.amqp.rabbit.core.RabbitTemplate;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.stereotype.Service;

@Service
public class NotificationProducer {

    private final RabbitTemplate rabbitTemplate;

    @Autowired
    public NotificationProducer(RabbitTemplate rabbitTemplate) {
        this.rabbitTemplate = rabbitTemplate;
    }

    /**
     * Đẩy yêu cầu gửi email vào hàng đợi bất đồng bộ của RabbitMQ.
     * Quá trình này diễn ra cực nhanh (< 2ms), giải phóng API khỏi nghẽn cổ chai.
     */
    public void enqueueEmail(EmailMessage message) {
        rabbitTemplate.convertAndSend(
            RabbitMQConfig.NOTIFICATION_EXCHANGE,
            RabbitMQConfig.EMAIL_ROUTING_KEY,
            message
        );
    }
}
```

#### 3. Dịch vụ tiêu thụ tin nhắn Consumer (`NotificationConsumer.java`):
```java
package session5.bai2;

import org.springframework.amqp.rabbit.annotation.RabbitListener;
import org.springframework.stereotype.Service;

@Service
public class NotificationConsumer {

    /**
     * Lắng nghe hàng đợi email-notification-queue để xử lý gửi email bất đồng bộ.
     * Có thể mở rộng số lượng luồng (concurrency) để xử lý song song nhiều email cùng lúc.
     */
    @RabbitListener(queues = RabbitMQConfig.EMAIL_QUEUE, concurrency = "5-10")
    public void processEmailNotification(EmailMessage message) {
        try {
            // Giả lập gọi API bên thứ ba (SendGrid) để gửi email
            sendEmailViaThirdParty(message);
            System.out.println("Gửi email thành công tới: " + message.getToEmail());
        } catch (Exception e) {
            // Khi đối tác sập, ném ngoại lệ để RabbitMQ đưa tin nhắn vào cơ chế retry
            System.err.println("Gửi email thất bại tới: " + message.getToEmail() + ". Đang kích hoạt thử lại...");
            throw new RuntimeException("SendGrid API Error, triggering retry", e);
        }
    }

    private void sendEmailViaThirdParty(EmailMessage message) throws Exception {
        // Logica gọi API đối tác thực tế ở đây
        Thread.sleep(100); // Giả lập độ trễ kết nối mạng 100ms
    }
}
```
