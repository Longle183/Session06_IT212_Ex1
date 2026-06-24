# BÀI 1: Thực hành Tối ưu hóa Lưu trữ Giỏ hàng (What-if Scenario & Multiple Options)

## 1. Phân tích bối cảnh

Trong hệ thống thương mại điện tử như SpeedyCart, giỏ hàng là dữ liệu có tần suất đọc/ghi rất cao. Mỗi thao tác thêm sản phẩm, xóa sản phẩm hoặc cập nhật số lượng đều tạo ra yêu cầu ghi dữ liệu.

Nếu mọi thao tác đều ghi trực tiếp xuống cơ sở dữ liệu quan hệ (SQL Database), hệ thống sẽ gặp các vấn đề:

* Tăng độ trễ phản hồi cho người dùng.
* Tạo áp lực lớn lên Database.
* Khó mở rộng khi số lượng người dùng tăng cao.

Do đó cần thiết kế một Prompt đa chiều để AI không chỉ đề xuất một công nghệ duy nhất mà còn:

* Đưa ra nhiều phương án lựa chọn.
* Phân tích ưu/nhược điểm (Trade-offs).
* Xem xét các tình huống rủi ro thực tế (What-if Scenario).
* Đề xuất phương án triển khai cụ thể bằng mã nguồn Java Spring Boot.

---

# 2. Prompt tối ưu

```text
Role:
Bạn là một System Architect chuyên thiết kế hệ thống thương mại điện tử quy mô lớn.

Goal:
Hãy tư vấn giải pháp lưu trữ dữ liệu giỏ hàng tạm thời (Shopping Cart) cho hệ thống SpeedyCart có lưu lượng truy cập cao.

Context:
Hiện tại hệ thống đang ghi trực tiếp dữ liệu giỏ hàng vào SQL Database.
Tần suất đọc/ghi rất lớn khiến cơ sở dữ liệu bị nghẽn và tăng độ trễ.

Constraint:

1. Đề xuất ít nhất 3 phương án lưu trữ:
   - SQL Database
   - Redis In-memory Cache
   - Client-side Session/Cookie

2. Lập bảng so sánh theo các tiêu chí:
   - Tốc độ đọc/ghi
   - Tính đồng nhất dữ liệu
   - Khả năng chịu lỗi/mất dữ liệu
   - Độ phức tạp triển khai

3. Phân tích What-if Scenario:

   Nếu Redis Cluster bị crash hoặc mất điện đột ngột:
   - Điều gì sẽ xảy ra?
   - Làm sao giảm thiểu mất dữ liệu?
   - Phân tích Redis Persistence:
     + RDB
     + AOF
   - Đề xuất cơ chế fallback ghi xuống SQL Database.

4. Viết mã nguồn cấu hình RedisTemplate bằng Java Spring Boot.

Format:
- Trình bày bằng tiếng Việt.
- Có bảng so sánh.
- Có phần phân tích kiến trúc.
- Có mã nguồn Java hoàn chỉnh.
```

---

# 3. Minh chứng chạy thực tế

## Prompt gửi AI

(Chính là prompt ở phần trên)

---

## Phản hồi của AI

### Các phương án lưu trữ Shopping Cart

| Phương án                  | Mô tả                                     |
| -------------------------- | ----------------------------------------- |
| SQL Database               | Lưu trực tiếp vào cơ sở dữ liệu quan hệ   |
| Redis In-memory Cache      | Lưu trên bộ nhớ RAM với tốc độ rất cao    |
| Client-side Session/Cookie | Lưu trực tiếp trên trình duyệt người dùng |

---

### Bảng so sánh Trade-offs

| Tiêu chí               | SQL Database | Redis Cache | Session/Cookie |
| ---------------------- | ------------ | ----------- | -------------- |
| Tốc độ đọc             | Trung bình   | Rất nhanh   | Rất nhanh      |
| Tốc độ ghi             | Trung bình   | Rất nhanh   | Rất nhanh      |
| Tính đồng nhất dữ liệu | Rất cao      | Cao         | Thấp           |
| Khả năng mất dữ liệu   | Thấp         | Trung bình  | Cao            |
| Khả năng mở rộng       | Trung bình   | Cao         | Cao            |
| Độ phức tạp triển khai | Thấp         | Trung bình  | Thấp           |

---

### Đề xuất kiến trúc tối ưu

Kiến trúc phù hợp nhất:

1. Redis làm nơi lưu giỏ hàng chính.
2. SQL Database làm nơi lưu dự phòng.
3. Đồng bộ dữ liệu theo cơ chế bất đồng bộ.

Luồng xử lý:

User
→ Application
→ Redis
→ SQL Backup

Mục tiêu:

* Giảm tải Database.
* Tăng tốc độ phản hồi.
* Giảm nguy cơ mất dữ liệu.

---

### What-if Scenario

#### Tình huống

Redis Cluster bị crash hoặc mất nguồn điện đột ngột.

#### Hậu quả

Nếu Redis chỉ lưu dữ liệu trên RAM:

* Toàn bộ dữ liệu giỏ hàng chưa được persist sẽ mất.
* Người dùng có thể thấy giỏ hàng trống sau khi hệ thống khởi động lại.

---

### Giải pháp Redis Persistence

#### RDB (Redis Database Snapshot)

Nguyên lý:

* Chụp snapshot định kỳ.
* Ghi dữ liệu xuống file dump.rdb.

Ưu điểm:

* Tốc độ cao.
* File backup nhỏ.

Nhược điểm:

* Có thể mất dữ liệu giữa hai lần snapshot.

Ví dụ:

```properties
save 60 1000
```

---

#### AOF (Append Only File)

Nguyên lý:

* Ghi lại mọi lệnh ghi dữ liệu.

Ưu điểm:

* Hạn chế mất dữ liệu.

Nhược điểm:

* File lớn hơn.
* Tốn tài nguyên hơn.

Ví dụ:

```properties
appendonly yes
appendfsync everysec
```

---

### Giải pháp tối ưu thực tế

Kết hợp:

* Redis RDB
* Redis AOF
* SQL Database Backup

Chiến lược:

1. Ghi dữ liệu giỏ hàng vào Redis.
2. Định kỳ đồng bộ xuống SQL.
3. Khi Redis gặp sự cố:

   * Đọc dữ liệu từ SQL.
   * Khôi phục Redis Cache.

Kiến trúc:

Application
→ Redis (Primary)

Application
→ SQL Database (Backup)

---

### Mã nguồn cấu hình RedisTemplate bằng Spring Boot

```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.connection.RedisConnectionFactory;
import org.springframework.data.redis.core.RedisTemplate;
import org.springframework.data.redis.serializer.StringRedisSerializer;
import org.springframework.data.redis.serializer.GenericJackson2JsonRedisSerializer;

@Configuration
public class RedisConfig {

    @Bean
    public RedisTemplate<String, Object> redisTemplate(
            RedisConnectionFactory connectionFactory) {

        RedisTemplate<String, Object> template =
                new RedisTemplate<>();

        template.setConnectionFactory(connectionFactory);

        template.setKeySerializer(
                new StringRedisSerializer());

        template.setValueSerializer(
                new GenericJackson2JsonRedisSerializer());

        template.setHashKeySerializer(
                new StringRedisSerializer());

        template.setHashValueSerializer(
                new GenericJackson2JsonRedisSerializer());

        template.afterPropertiesSet();

        return template;
    }
}
```

### Giải thích

* StringRedisSerializer dùng cho key.
* GenericJackson2JsonRedisSerializer dùng cho object.
* Tránh lưu dữ liệu dạng binary khó đọc.
* Hỗ trợ lưu trữ object ShoppingCart an toàn.
* Có thể mở rộng dễ dàng trong môi trường Spring Boot production.
