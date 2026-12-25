# BÁO CÁO KỸ THUẬT: QUẢN LÝ LOG TẬP TRUNG VỚI ELK / EFK STACK & FILEBEAT

- **Dự án**: StoreX Centralized Logging Platform
- **Công nghệ**: Elasticsearch `7.17.0`, Logstash `7.17.0`, Kibana `7.17.0`, Filebeat `7.17.0`, Spring Boot Logback, Docker Compose
- **Tác giả**: NamNT (NamNTHE176286)
- **Repository**: [NamNT2942003/17](https://github.com/NamNT2942003/17)

---

## CẤU TRÚC THƯ MỤC DỰ ÁN

```text
17/
├── bai1/
│   └── docker-compose.yml      # Bài tập 1: Sửa kết nối Kibana -> Elasticsearch (port 9200)
├── bai2/
│   ├── docker-compose.yml      # Bài tập 2: Triển khai cụm ELK với Logstash TCP port 5000
│   └── logstash.conf           # Cấu hình codec => json_lines parse JSON từ Spring Boot
├── bai3/
│   ├── docker-compose.yml      # Bài tập 3: Cụm ELK tách Index động theo từng Microservice
│   └── logstash.conf           # Cấu hình index => "%{[app_name]}-%{+YYYY.MM.dd}"
├── bai4/
│   └── logback-spring.xml      # Bài tập 4: Bọc LogstashTcpSocketAppender bằng AsyncAppender
├── bai5/
│   ├── docker-compose.yml      # Bài tập 5: Kiến trúc Filebeat đọc shared volume đẩy thẳng ES
│   ├── filebeat.yml            # Cấu hình Filebeat filestream đọc storex.log
│   └── logs/
│       └── storex.log          # File log mẫu sinh ra từ ứng dụng StoreX
└── README.md
```

---

## BÀI TẬP 1: KHỞI TẠO MÔI TRƯỜNG EFK/ELK STACK VỚI DOCKER COMPOSE

### 1. Phân tích nguyên nhân lỗi
- **Hiện tượng**: Kibana liên tục báo lỗi `Elasticsearch is unreachable` / `Kibana server is not ready yet`.
- **Nguyên nhân**:
  - Elasticsearch mở 2 cổng với mục đích hoàn toàn khác nhau:
    - **Port `9300` (Transport Port)**: Giao thức TCP nhị phân nội bộ để các node Elasticsearch giao tiếp trong cluster.
    - **Port `9200` (HTTP Port)**: Giao thức RESTful HTTP để client bên ngoài (Kibana, Logstash, Filebeat, trình duyệt) truy vấn dữ liệu.
  - Cấu hình cũ đặt `ELASTICSEARCH_HOSTS=http://elasticsearch:9300` khiến Kibana gửi HTTP request vào cổng TCP transport `9300`.
  - Ngoài ra, cấu hình gốc thiếu ánh xạ `ports` (`5601:5601` và `9200:9200`) ra máy host.

### 2. Giải pháp ([`bai1/docker-compose.yml`](bai1/docker-compose.yml))
- Đổi `ELASTICSEARCH_HOSTS=http://elasticsearch:9200`.
- Bổ sung `ports: ["5601:5601"]` cho Kibana, `ports: ["9200:9200"]` và `healthcheck` cho Elasticsearch để Kibana chỉ khởi động sau khi Elasticsearch đã sẵn sàng.

### 3. Lệnh chạy & kiểm chứng
```bash
cd bai1
docker compose up -d
# Kiểm tra Elasticsearch (port 9200) và giao diện Kibana (http://localhost:5601)
curl http://localhost:9200/_cluster/health?pretty
```

---

## BÀI TẬP 2: CẤU HÌNH LOGSTASH NHẬN LOG JSON TỪ SPRING BOOT

### 1. Phân tích nguyên nhân lỗi
- **Hiện tượng**: Backend StoreX dùng Logback gửi JSON qua TCP cổng `5000`, nhưng Logstash không parse được các trường JSON hoặc lưu toàn bộ thành một chuỗi string thô trong trường `message`.
- **Nguyên nhân**:
  - Plugin `tcp` input của Logstash mặc định sử dụng codec `line`/`plain` (coi toàn bộ dòng nhận được là chuỗi văn bản thô).
  - Với luồng TCP gửi từng bản ghi JSON phân tách bởi dấu xuống dòng (`\n`) từ `LogstashTcpSocketAppender`, cần khai báo **`codec => json_lines`** để Logstash tách theo từng dòng và parse thành các trường JSON có cấu trúc.

### 2. Giải pháp ([`bai2/logstash.conf`](bai2/logstash.conf))
```ruby
input {
  tcp {
    port => 5000
    codec => json_lines
  }
}

output {
  elasticsearch {
    hosts => ["http://elasticsearch:9200"]
    index => "storex-logs-%{+YYYY.MM.dd}"
  }
  stdout {
    codec => rubydebug
  }
}
```

### 3. Lệnh chạy & kiểm chứng
```bash
cd bai2
docker compose up -d
# Giả lập gửi 1 dòng log JSON qua TCP port 5000
echo '{"level":"INFO","service":"storex","order_id":"ORD-101","msg":"Payment completed"}' | nc localhost 5000
```

---

## BÀI TẬP 3: PHÂN LOẠI LOG THEO INDEX TRÊN ELASTICSEARCH

### 1. Phân tích nguyên nhân lỗi
- **Hiện tượng**: Log của `user-service` và `order-service` đều bị gộp chung vào một index cố định `logstash-YYYY.MM.dd`.
- **Nguyên nhân**: Tiền tố index đang bị hardcode là `"logstash-%{+YYYY.MM.dd}"` thay vì tham chiếu động tới trường định danh ứng dụng trong payload JSON.

### 2. Giải pháp ([`bai3/logstash.conf`](bai3/logstash.conf))
- Sử dụng cú pháp tham chiếu trường động (Sprintf field reference) của Logstash: `index => "%{[app_name]}-%{+YYYY.MM.dd}"`.
- Bổ sung khối `filter` chuẩn hóa chữ thường (`lowercase`) và gán giá trị dự phòng `unknown-service` nếu bản ghi bị thiếu trường `app_name` (do Elasticsearch yêu cầu tên index viết thường và không chứa ký tự `%`, `{`, `[`).

```ruby
output {
  elasticsearch {
    hosts => ["http://elasticsearch:9200"]
    index => "%{[app_name]}-%{+YYYY.MM.dd}"
  }
}
```

### 3. Lệnh chạy & kiểm chứng
```bash
cd bai3
docker compose up -d
# Gửi log mẫu cho user-service và order-service
echo '{"app_name":"user-service","level":"INFO","message":"User login success"}' | nc localhost 5000
echo '{"app_name":"order-service","level":"INFO","message":"Order created"}' | nc localhost 5000

# Kiểm tra danh sách index đã được tách riêng trên Elasticsearch
curl "http://localhost:9200/_cat/indices?v"
# Kết quả hiển thị: user-service-2026.xx.xx và order-service-2026.xx.xx
```

---

## BÀI TẬP 4: PHÂN TÍCH VÀ SỬA LỖI LOST LOG / BLOCK APP KHI LOGSTASH NGHẼN

### 1. Phân tích: Vì sao TCP Appender đồng bộ làm chậm và gây treo hệ thống chính?
- Khi ghi log đồng bộ trực tiếp qua TCP (`LogstashTcpSocketAppender` không cấu hình cơ chế bất đồng bộ phù hợp hoặc bị đầy buffer chặn luồng), chính **luồng xử lý nghiệp vụ của Spring Boot** (ví dụ: Tomcat HTTP worker thread) phải chờ I/O mạng.
- Vào đợt Sale (**10.000 dòng log/giây**), Logstash xử lý không kịp khiến **TCP Receive Window đầy (TCP Backpressure)** hoặc kết nối rơi vào trạng thái chờ Timeout.
- Các worker thread của Tomcat bị khóa cứng (block) tại lệnh `logger.info(...)` -> **cạn kiệt Thread Pool (Thread Pool Exhaustion)** -> API đặt hàng/thanh toán của StoreX bị treo dây chuyền.

### 2. Giải pháp ([`bai4/logback-spring.xml`](bai4/logback-spring.xml))
Bọc `LOGSTASH_TCP` bên trong `ch.qos.logback.classic.AsyncAppender`:
- **`<queueSize>16384</queueSize>`**: Mở rộng bộ đệm hàng đợi trong RAM (mặc định chỉ `256`) để hấp thụ lưu lượng đột biến đợt Sale.
- **`<neverBlock>true</neverBlock>`**: Đảm bảo luồng nghiệp vụ chính dùng cơ chế non-blocking (`offer()`), tuyệt đối không bao giờ treo ứng dụng chính ngay cả khi Logstash chết hoàn toàn.
- **`<discardingThreshold>0</discardingThreshold>`**: Giữ trọn vẹn cả log `INFO` cho đến khi hàng đợi đầy 100%.
- **`<customFields>{"app_name":"${APP_NAME}"}</customFields>`**: Tự động đính kèm tên ứng dụng từ `spring.application.name` để tương thích trực tiếp với Bài tập 3.

---

## BÀI TẬP 5: TRIỂN KHAI FILEBEAT THAY VÌ LOGSTASH TCP

### 1. Phân tích ưu điểm kiến trúc Filebeat
- **Decoupling hoàn toàn**: Spring Boot chỉ ghi log ra file cục bộ (`/var/log/storex/storex.log`) như truyền thống — tốc độ ghi đĩa tuần tự cực nhanh, hoàn toàn không phụ thuộc mạng và không hề biết tới sự tồn tại của cụm EFK.
- **Chống mất log (Zero Lost Log) & Backpressure tự động**: Filebeat là agent siêu nhẹ (viết bằng Go), đọc file từ volume dùng chung và ghi nhớ vị trí dòng đã đọc (`offset`) trong `registry`. Nếu Elasticsearch quá tải hoặc bảo trì, Filebeat tự tạm dừng và đọc tiếp từ đúng vị trí cũ khi Elasticsearch phục hồi.

### 2. Giải pháp ([`bai5/filebeat.yml`](bai5/filebeat.yml) & [`bai5/docker-compose.yml`](bai5/docker-compose.yml))
- Sử dụng input `filestream` đọc `/var/log/storex/storex.log` từ shared volume `./logs:/var/log/storex:ro`.
- Cấu hình `output.elasticsearch` đẩy thẳng dữ liệu vào `http://elasticsearch:9200` với index `storex-filebeat-%{+yyyy.MM.dd}`.
- Truyền tham số `--strict.perms=false` cho container Filebeat để tương thích với quyền bind-mount file cấu hình từ Docker Desktop trên Windows.

### 3. Lệnh chạy & kiểm chứng
```bash
cd bai5
docker compose up -d
# Kiểm tra index do Filebeat đẩy lên Elasticsearch
curl "http://localhost:9200/_cat/indices/storex-filebeat-*?v"
# Truy cập Kibana tại http://localhost:5601 -> Stack Management -> Index Patterns -> Tạo pattern "storex-filebeat-*"
```
