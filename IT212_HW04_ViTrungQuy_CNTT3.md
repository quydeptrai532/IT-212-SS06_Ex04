1. Nội dung Prompt học tập kiến thức kỹ thuật
Bạn hãy copy đoạn Prompt sau và gửi cho AI để nhận về một bài giảng thiết kế riêng:

Vai Trò:
Bạn là một Tech Lead kiêm Senior Java Developer giàu kinh nghiệm. Bạn chuyên đào tạo các kỹ sư cấp dưới về Spring WebFlux và kiến trúc Non-blocking.

Mục Tiêu:
Giúp tôi hiểu rõ cơ chế hoạt động bất đồng bộ của thư viện WebClient trong Spring Boot, phân tích lợi ích của nó so với RestTemplate, và hướng dẫn tôi viết code tích hợp API giao hàng (có timeout và tự động retry).

Ngữ Cảnh:
Tôi cần đồng bộ đơn hàng sang hệ thống của đối tác vận chuyển (như Giao Hàng Nhanh) sau khi khách hàng đặt hàng thành công. Tôi không muốn I/O mạng của việc gọi API này làm nghẽn (block) luồng xử lý chính. Tôi chưa từng dùng WebClient trước đây.

Ràng Buộc và Định Dạng Đầu Ra:
Trình bày theo đúng 3 phần dưới đây:

Phần 1 - Giải thích đa cấp độ (Level-based Explanation): >   * Cấp độ 1 (Người mới bắt đầu): Dùng phép ẩn dụ về việc gọi món ăn tại một nhà hàng đông khách để giải thích sự khác biệt giữa Blocking và Non-blocking.

Cấp độ 2 (Senior Developer): Giải thích sâu về mặt kỹ thuật sử dụng các thuật ngữ như Event Loop, Thread Pool, Reactive Streams, và các kiểu dữ liệu Mono/Flux.

Phần 2 - So sánh chi tiết (Comparative Analysis): Lập một bảng so sánh trực quan giữa RestTemplate (Blocking) và WebClient (Non-blocking). Các tiêu chí bắt buộc: Mô hình I/O, Mức tiêu thụ tài nguyên hệ thống (Thread, RAM), và Khả năng chịu tải khi có 10,000 yêu cầu đồng thời.

Phần 3 - Thực hành (Practical Examples): Viết class DeliveryIntegrationService bằng Java Spring Boot sử dụng WebClient để gửi POST request. Bắt buộc cấu hình: Connection/Response Timeout là 5 giây, cơ chế Retry tự động 3 lần (với độ trễ tăng dần) nếu gặp lỗi mạng hoặc Timeout, và ghi log bằng @Slf4j ở các bước tương ứng.

2. Minh chứng chạy thực tế (Log phản hồi của AI)
Dưới đây là nguyên văn nội dung bài giảng và mã nguồn AI sẽ cung cấp cho bạn:

Phần 1: Giải thích đa cấp độ (Level-based Explanation)
Cấp độ 1: Giải thích qua phép ẩn dụ (Dành cho người mới bắt đầu)
Hãy tưởng tượng luồng xử lý (Thread) trong server của bạn giống như một Nhân viên thu ngân tại cửa hàng thức ăn nhanh.

Với RestTemplate (Blocking): Khách đến order món gà rán. Nhân viên nhập máy, gọi vào bếp làm, và... đứng im chờ ở quầy suốt 5 phút cho đến khi bếp giao món gà rán đó. Trong 5 phút đó, 10 khách hàng xếp hàng phía sau không được phục vụ, tạo ra một hàng chờ nghẽn cứng.

Với WebClient (Non-blocking): Khách order món. Nhân viên đưa cho khách một thiết bị rung (Buzzer) và nói "Khi nào bếp làm xong, cái này sẽ rung". Ngay lập tức, nhân viên quay sang phục vụ khách tiếp theo. Khi bếp báo xong, nhân viên chỉ việc lấy món đưa cho khách. Một nhân viên có thể tiếp nhận hàng trăm order mà không bị đứng nghẽn.

Cấp độ 2: Góc nhìn kỹ thuật sâu (Dành cho Senior Developer)
Về bản chất, WebClient được xây dựng trên nền tảng Reactive Streams (thông qua Project Reactor) và sử dụng cơ chế Event Loop (thường là Netty) thay vì mô hình Thread-per-request truyền thống của Tomcat.

Khi bạn dùng WebClient gọi API bên thứ ba, thread gọi API không bị đẩy vào trạng thái WAITING hay BLOCKED ở tầng OS để chờ I/O mạng trả về. Nhiệm vụ chờ I/O được giao cho một số lượng rất nhỏ các thread của Event Loop.

Khi network socket có dữ liệu trả về, một event sẽ được ném vào Event Loop, và thư viện sẽ đánh thức một thread bất kỳ để tiếp tục xử lý kết quả.

Dữ liệu trả về được gói trong Mono (cho 0 hoặc 1 kết quả - ví dụ trả về 1 Object Đơn hàng) hoặc Flux (cho 0 đến N kết quả - dạng stream).

Phần 2: Phân tích so sánh (Comparative Analysis)
Dưới đây là bảng so sánh khi hệ thống phải gọi API vận chuyển cho 10,000 đơn hàng đồng thời:

Tiêu chí	RestTemplate (Blocking I/O)	WebClient (Non-blocking I/O)
Mô hình I/O	Synchronous, Blocking.	Asynchronous, Non-blocking.
Tiêu thụ Thread	Cần 10,000 Threads (Mỗi request khóa cứng 1 thread).	Chỉ cần vài Threads (Tương đương số core CPU) chạy Event Loop.
Tiêu thụ RAM	Cực kỳ lớn (Khoảng 1MB RAM/Thread → tốn ∼ 10GB RAM chỉ để... chờ đợi).	Rất thấp (Không tốn bộ nhớ cấp phát thêm stack cho thread mới).
10,000 concurrent reqs	Nổ OutOfMemoryError hoặc cạn kiệt Connection Pool. Sập hệ thống.	Xử lý mượt mà, tài nguyên CPU và RAM duy trì ở mức ổn định.
Phần 3: Ví dụ thực tế (Practical Implementation)
Dưới đây là mã nguồn chuẩn, an toàn và tối ưu tài nguyên cho DeliveryIntegrationService.

Java
import io.netty.channel.ChannelOption;
import io.netty.handler.timeout.ReadTimeoutHandler;
import io.netty.handler.timeout.WriteTimeoutHandler;
import lombok.extern.slf4j.Slf4j;
import org.springframework.http.HttpHeaders;
import org.springframework.http.MediaType;
import org.springframework.http.client.reactive.ReactorClientHttpConnector;
import org.springframework.stereotype.Service;
import org.springframework.web.reactive.function.client.WebClient;
import org.springframework.web.reactive.function.client.WebClientRequestException;
import org.springframework.web.reactive.function.client.WebClientResponseException;
import reactor.core.publisher.Mono;
import reactor.netty.http.client.HttpClient;
import reactor.util.retry.Retry;

import java.time.Duration;
import java.util.concurrent.TimeoutException;

@Slf4j
@Service
public class DeliveryIntegrationService {

    private final WebClient webClient;

    public DeliveryIntegrationService(WebClient.Builder webClientBuilder) {
        // Cấu hình HttpClient của Netty để thiết lập Timeout ở tầng TCP/IP
        HttpClient httpClient = HttpClient.create()
                .option(ChannelOption.CONNECT_TIMEOUT_MILLIS, 5000) // Timeout khi mở kết nối (5s)
                .doOnConnected(conn -> 
                    conn.addHandlerLast(new ReadTimeoutHandler(5))   // Timeout khi đọc dữ liệu (5s)
                        .addHandlerLast(new WriteTimeoutHandler(5))); // Timeout khi ghi dữ liệu (5s)

        // Khởi tạo WebClient với HttpClient đã cấu hình
        this.webClient = webClientBuilder
                .baseUrl("https://api.giaohangnhanh.vn/v3")
                .clientConnector(new ReactorClientHttpConnector(httpClient))
                .defaultHeader(HttpHeaders.CONTENT_TYPE, MediaType.APPLICATION_JSON_VALUE)
                .build();
    }

    /**
     * Phương thức bất đồng bộ để gửi đơn hàng sang hệ thống vận chuyển.
     * Trả về một Mono<String> chứa mã vận đơn.
     */
    public Mono<String> syncOrderToDeliveryPartner(OrderDTO orderDTO) {
        log.info("Bắt đầu gửi đơn hàng {} sang đối tác vận chuyển...", orderDTO.getOrderId());

        return webClient.post()
                .uri("/orders/create")
                .bodyValue(orderDTO)
                .retrieve()
                .bodyToMono(String.class)
                .retryWhen(Retry.backoff(3, Duration.ofSeconds(2)) // Thử lại tối đa 3 lần, delay bắt đầu là 2s
                        .filter(throwable -> 
                            throwable instanceof TimeoutException || 
                            throwable instanceof WebClientRequestException ||
                            (throwable instanceof WebClientResponseException && 
                            ((WebClientResponseException) throwable).getStatusCode().is5xxServerError()))
                        .doBeforeRetry(retrySignal -> 
                            log.warn("Lỗi mạng/Timeout khi gọi API. Đang thử lại lần thứ {}/3...", 
                                     retrySignal.totalRetries() + 1))
                )
                .doOnSuccess(trackingCode -> 
                        log.info("Đồng bộ thành công! Mã vận đơn của đơn hàng {}: {}", 
                                 orderDTO.getOrderId(), trackingCode))
                .doOnError(error -> 
                        log.error("Đồng bộ thất bại đơn hàng {} sau nhiều lần thử: {}", 
                                  orderDTO.getOrderId(), error.getMessage()));
    }
}
