1. Project overview and business requirement
2. Complete architecture and ports
3. Core definitions
4. Request flow from Postman to database
5. Eureka Server - code and purpose
6. API Gateway - code and routing
7. Product Service
8. Inventory Service
9. Payment Service and idempotency
10. Order Service orchestration
11. WebClient and service-to-service communication
12. Database design
13. Idempotency end-to-end
14. Testing in Postman
15. Common errors and fixes
16. Production improvements
17. 1. Project Overview and Business Requirement
This project is an e-commerce-style Spring Boot microservices application. A client places an order through one common API Gateway URL. The Order Service then validates the product, checks inventory, calls the Payment Service, stores payment details, and finally saves the order. Eureka Server provides service discovery so services can call each other using service names instead of fixed ports.
Main business requirement
When a customer places an order, the system must confirm that the product exists, confirm that enough stock is available, process the payment only once, and save the order only after a successful payment.

Business flow
Customer sends order request
        |
        v
API Gateway receives request
        |
        v
Order Service
  1. Check duplicate Idempotency-Key
  2. Validate product through Product Service
  3. Check stock through Inventory Service
  4. Calculate total amount
  5. Process payment through Payment Service
  6. Save payment ID, status and idempotency key
  7. Save and return order

2. Complete Architecture and Ports
Postman / Frontend
       |
       v
API Gateway : 8080
       |
       +----------------+----------------+----------------+
       |                |                |                |
       v                v                v                v
Product Service     Order Service   Inventory Service  Payment Service
    :8089              :8082             :8083            :8085
       \                |                 /                 /
        \               |                /                 /
         +--------------+---------------+-----------------+
                         |
                         v
                  Eureka Server : 8761

Each business service owns its own MySQL database.

Component	Port	Main responsibility	Database
Eureka Server	8761	Service registry and discovery	No business DB
API Gateway	8080	Single entry point and routing	No business DB
Product Service	8089	Product details and price	product_db
Order Service	8082	Coordinates full order flow	order_db
Inventory Service	8083	Stock availability	inventory_db
Payment Service	8085	Payment processing and idempotency	payment_db

3. Core Definitions
Microservice: A small independently deployable application responsible for one business capability.
Service discovery: A mechanism through which services find the current network address of another service.
Eureka Server: A registry where microservices register their service name, IP address and port.
API Gateway: The single external entry point that routes client requests to the correct microservice.
DTO: A Data Transfer Object used to exchange request and response data between layers or services.
Entity: A Java class mapped to a database table using JPA annotations.
Repository: A Spring Data interface that performs database operations.
Service layer: The layer that contains business rules, validation and orchestration.
WebClient: Spring HTTP client used by one service to call another service.
Load balancing: Selecting one healthy service instance when multiple instances are available.
Idempotency: Processing repeated identical requests only once and returning the same result for retries.
Unique constraint: A database rule that prevents duplicate values, such as duplicate idempotency keys.
4. Complete Request Flow
Example request
POST http://localhost:8080/orders
Header: Idempotency-Key: order-001
Body:
{
  "productId": 3,
  "quantity": 6
}

1.	API Gateway receives /orders and routes it to lb://ORDERSERVICE using Eureka.
2.	OrderController reads the JSON body and Idempotency-Key header.
3.	OrderServiceImpl first searches the order database for the same idempotency key.
4.	If the key already exists with the same product and quantity, the existing order is returned immediately.
5.	For a new key, Order Service calls Product Service to obtain product data and price.
6.	Order Service calls Inventory Service with productId and requested quantity.
7.	If stock is available, Order Service calculates price x quantity using BigDecimal.
8.	Order Service calls Payment Service and forwards an idempotency key.
9.	Payment Service checks whether the payment key already exists. A repeated request returns the same payment.
10.	After SUCCESS, Order Service stores paymentId, paymentStatus and idempotencyKey, then saves the order.
5. Eureka Server
Eureka Server is the service registry. Every microservice registers its application name and address. Order Service and API Gateway query Eureka instead of hardcoding host names and ports.
Main dependency
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-server</artifactId>
</dependency>

Main class
@SpringBootApplication
@EnableEurekaServer
public class EurekaServerApplication {

    public static void main(String[] args) {
        SpringApplication.run(EurekaServerApplication.class, args);
    }
}

application.properties
spring.application.name=EurekaServer
server.port=8761

eureka.client.register-with-eureka=false
eureka.client.fetch-registry=false

Line-by-line purpose
•	@EnableEurekaServer activates the Eureka registry functionality.
•	port 8761 is the conventional Eureka dashboard and registry port.
•	register-with-eureka=false because the registry does not need to register with itself.
•	fetch-registry=false because the server is the source of registry data in this local setup.
Important startup rule
Start Eureka Server first. If nothing listens on port 8761, clients show Connection refused and heartbeat/registration failures. Verify with: netstat -ano | findstr :8761

6. API Gateway
API Gateway gives clients one common base URL. It hides internal service ports and routes each path to the correct service through Eureka and Spring Cloud LoadBalancer.
Dependencies
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-gateway-server-webmvc</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.cloud</groupId>
    <artifactId>spring-cloud-starter-loadbalancer</artifactId>
</dependency>

Gateway properties
spring.application.name=ApiGateway
server.port=8080

eureka.client.service-url.defaultZone=http://localhost:8761/eureka/

spring.cloud.gateway.server.webmvc.routes[0].id=product-service
spring.cloud.gateway.server.webmvc.routes[0].uri=lb://PRODUCTSERVICE
spring.cloud.gateway.server.webmvc.routes[0].predicates[0]=Path=/products/**

spring.cloud.gateway.server.webmvc.routes[1].id=order-service
spring.cloud.gateway.server.webmvc.routes[1].uri=lb://ORDERSERVICE
spring.cloud.gateway.server.webmvc.routes[1].predicates[0]=Path=/orders/**

spring.cloud.gateway.server.webmvc.routes[2].id=inventory-service
spring.cloud.gateway.server.webmvc.routes[2].uri=lb://INVENTORYSERVICE
spring.cloud.gateway.server.webmvc.routes[2].predicates[0]=Path=/inventory/**

spring.cloud.gateway.server.webmvc.routes[3].id=payment-service
spring.cloud.gateway.server.webmvc.routes[3].uri=lb://PAYMENTSERVICE
spring.cloud.gateway.server.webmvc.routes[3].predicates[0]=Path=/payments/**

Meaning of lb://
lb:// tells the gateway to use Spring Cloud LoadBalancer. The service name is looked up in Eureka. Therefore, the gateway can route to Product Service even if the actual port changes from 8081 to 8089.
Why clients should use the gateway
Without a gateway, the client must know every service URL. With the gateway, Postman or the frontend uses only localhost:8080 and route paths such as /orders, /products, /inventory and /payments.

7. Product Service
Product Service owns product data such as product ID, name and price. Order Service calls it before placing an order.
Typical entity
@Entity
@Data
@NoArgsConstructor
@AllArgsConstructor
public class Product {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
    private Double price;
}

Typical endpoint
@GetMapping("/{id}")
public Product getProductById(@PathVariable Long id) {
    return productRepository.findById(id)
        .orElseThrow(() -> new RuntimeException("Product not found"));
}

Why Order Service has its own Product DTO
Order Service should not import the Product entity from Product Service. It creates its own Product DTO matching the JSON response. This keeps services loosely coupled.
@Data
public class Product {
    private Long id;
    private String name;
    private Double price;
}

8. Inventory Service
Inventory Service owns stock information. It answers whether the requested quantity is available for a product.
Entity and repository
@Entity
@Data
@NoArgsConstructor
@AllArgsConstructor
public class Inventory {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private Long productId;
    private Integer availableQuantity;
}

public interface InventoryRepository
        extends JpaRepository<Inventory, Long> {
    Optional<Inventory> findByProductId(Long productId);
}

Service logic
public InventoryDto checkStock(Long productId,
                               Integer requiredQuantity) {

    Inventory inventory = inventoryRepository
        .findByProductId(productId)
        .orElseThrow(() ->
            new RuntimeException("Inventory not found: " + productId));

    boolean inStock = inventory.getAvailableQuantity()
            >= requiredQuantity;

    return new InventoryDto(
        productId,
        inventory.getAvailableQuantity(),
        inStock
    );
}

Logic explanation
•	findByProductId searches the inventory record for the requested product.
•	orElseThrow gives a clear error instead of a NullPointerException.
•	availableQuantity >= requiredQuantity is the stock business rule.
•	The DTO returns productId, available quantity and a boolean inStock value.
Controller endpoint
@GetMapping("/check")
public InventoryDto checkStock(
        @RequestParam Long productId,
        @RequestParam Integer quantity) {
    return inventoryService.checkStock(productId, quantity);
}

Exact URL
GET http://localhost:8080/inventory/check?productId=1&quantity=4. Avoid /check/? because trailing-slash matching can produce 404 in recent Spring versions.

9. Payment Service and Idempotency
Payment Service stores payment information and prevents duplicate payment processing. Idempotency is especially important because clients can retry after a timeout or users can click Pay multiple times.
Payment status enum
public enum PaymentStatus {
    SUCCESS,
    FAILED,
    PENDING
}

An enum does not require @Data. It restricts status values and prevents inconsistent strings such as success, Success and OK.
Payment entity
@Entity
@Table(name = "payments",
       uniqueConstraints = @UniqueConstraint(
          name = "uk_payment_idempotency_key",
          columnNames = "idempotency_key"))
@Data
@NoArgsConstructor
@AllArgsConstructor
public class Payment {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private Long orderReference;
    private Long productId;
    private Integer quantity;
    private BigDecimal amount;

    @Enumerated(EnumType.STRING)
    private PaymentStatus status;

    @Column(name = "idempotency_key", nullable = false, unique = true)
    private String idempotencyKey;
}

Payment service idempotency logic
@Transactional
public PaymentResponse processPayment(PaymentRequest request,
                                      String idempotencyKey) {

    Payment existing = paymentRepository
        .findByIdempotencyKey(idempotencyKey)
        .orElse(null);

    if (existing != null) {
        boolean sameRequest =
            existing.getProductId().equals(request.getProductId())
            && existing.getQuantity().equals(request.getQuantity())
            && existing.getAmount().compareTo(request.getAmount()) == 0;

        if (!sameRequest) {
            throw new RuntimeException(
                "Idempotency key used with different payment data");
        }
        return mapToResponse(existing);
    }

    if (request.getAmount() == null
            || request.getAmount().signum() <= 0) {
        throw new RuntimeException("Amount must be greater than zero");
    }

    Payment payment = new Payment();
    payment.setOrderReference(request.getOrderReference());
    payment.setProductId(request.getProductId());
    payment.setQuantity(request.getQuantity());
    payment.setAmount(request.getAmount());
    payment.setStatus(PaymentStatus.SUCCESS);
    payment.setIdempotencyKey(idempotencyKey);

    return mapToResponse(paymentRepository.save(payment));
}

Who creates the idempotency key?
The client creates the key. For manual testing, any unique string is acceptable, for example payment-test-001 or order-001. In a real frontend or mobile app, a UUID is commonly generated. A retry of the same operation must reuse the same key; a new operation must use a new key.
Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000

10. Order Service - Main Orchestrator
Order Service is the orchestrator of this synchronous workflow. It coordinates Product, Inventory and Payment Services. It also implements order-level idempotency so a retry does not create a duplicate order row.
Order entity fields
@Entity
@Table(name = "orders")
@Data
@NoArgsConstructor
@AllArgsConstructor
public class Order {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private Long productId;
    private Integer quantity;
    private Long paymentId;

    @Enumerated(EnumType.STRING)
    private PaymentStatus paymentStatus;

    @Column(name = "idempotency_key", unique = true)
    private String idempotencyKey;
}

Repository
public interface OrderRepo extends JpaRepository<Order, Long> {
    Optional<Order> findByIdempotencyKey(String idempotencyKey);
}

Why the field name must match
Spring Data derives the query from the Java property name. findByIdempotencyKey requires a Java field exactly named idempotencyKey in Order. A database column alone is not enough.
Complete service method
public Order placeOrder(Order order, String idempotencyKey) {

    // 1. Order-level idempotency check
    Order existingOrder = orderRepo
        .findByIdempotencyKey(idempotencyKey)
        .orElse(null);

    if (existingOrder != null) {
        boolean sameRequest =
            existingOrder.getProductId().equals(order.getProductId())
            && existingOrder.getQuantity().equals(order.getQuantity());

        if (!sameRequest) {
            throw new RuntimeException(
                "Idempotency key used with different order data");
        }
        return existingOrder;
    }

    // 2. Validate product
    Product product = webClientBuilder.build()
        .get()
        .uri("http://PRODUCTSERVICE/products/"
             + order.getProductId())
        .retrieve()
        .bodyToMono(Product.class)
        .block();

    if (product == null) {
        throw new RuntimeException("Product Not Found");
    }

    // 3. Validate inventory
    InventoryDto inventory = webClientBuilder.build()
        .get()
        .uri(uriBuilder -> uriBuilder
            .scheme("http")
            .host("INVENTORYSERVICE")
            .path("/inventory/check")
            .queryParam("productId", order.getProductId())
            .queryParam("quantity", order.getQuantity())
            .build())
        .retrieve()
        .bodyToMono(InventoryDto.class)
        .block();

    if (inventory == null || !inventory.isInstock()) {
        throw new RuntimeException("Requested quantity not available");
    }

    // 4. Calculate total amount
    BigDecimal totalAmount = BigDecimal
        .valueOf(product.getPrice())
        .multiply(BigDecimal.valueOf(order.getQuantity()));

    // 5. Prepare payment request
    PaymentRequest paymentRequest = new PaymentRequest(
        System.currentTimeMillis(),
        order.getProductId(),
        order.getQuantity(),
        totalAmount
    );

    // 6. Call Payment Service
    PaymentResponse payment = webClientBuilder.build()
        .post()
        .uri("http://PAYMENTSERVICE/payments")
        .header("IdempotencyKey", idempotencyKey)
        .bodyValue(paymentRequest)
        .retrieve()
        .bodyToMono(PaymentResponse.class)
        .block();

    if (payment == null
            || payment.getStatus() != PaymentStatus.SUCCESS) {
        throw new RuntimeException("Payment failed");
    }

    // 7. Save final values
    order.setPaymentId(payment.getPaymentId());
    order.setPaymentStatus(payment.getStatus());
    order.setIdempotencyKey(idempotencyKey);

    return orderRepo.save(order);
}

Why the idempotency check must come first
If the check happens after Product, Inventory and Payment calls, every retry wastes network calls and may trigger a duplicate payment attempt. Checking first immediately returns the existing order and avoids all downstream processing.
Controller
@PostMapping
public ResponseEntity<Order> placeOrder(
        @RequestHeader("Idempotency-Key") String idempotencyKey,
        @RequestBody Order order) {

    return ResponseEntity.ok(
        orderService.placeOrder(order, idempotencyKey));
}

11. WebClient and Service-to-Service Communication
WebClient configuration
@Configuration
public class WebClientConfig {
    @Bean
    @LoadBalanced
    public WebClient.Builder webClientBuilder() {
        return WebClient.builder();
    }
}

Why @LoadBalanced is required
@LoadBalanced enables service-name resolution. Without it, http://PRODUCTSERVICE is treated as a normal DNS hostname and cannot be resolved. With it, Spring asks Eureka for a healthy instance.
Hardcoded URL versus service name
URL	Works when	Problem/benefit
http://localhost:8089/products/1	Local fixed port	Hardcoded; breaks if port changes
http://PRODUCTSERVICE/products/1	Eureka + @LoadBalanced	Dynamic discovery and load balancing
Common mistake
A @LoadBalanced WebClient must not call localhost. Spring treats localhost as a service name and logs: No servers available for service localhost.

12. Database Design
Each service owns its database. This prevents tight coupling and allows independent deployment and scaling.
product_db
  products(id, name, price)

inventory_db
  inventory(id, product_id, available_quantity)

payment_db
  payments(id, order_reference, product_id, quantity,
           amount, status, idempotency_key UNIQUE)

order_db
  orders(id, product_id, quantity, payment_id,
         payment_status, idempotency_key UNIQUE)

Why unique constraints are still needed
The application checks for an existing key before insert, but two requests can arrive at almost the same time. A database unique constraint is the final protection against concurrent duplicate inserts.
13. Idempotency End-to-End
First request
POST /orders
Idempotency-Key: order-001
Body: { productId: 3, quantity: 6 }

Result:
Order ID: 2
Payment ID: 3
Status: SUCCESS

Retry with same key and same body
Order Service finds order-001 and returns order ID 2. It does not call Product, Inventory or Payment again, and it does not create a new row.
Same key with different body
The service rejects the request because a key represents one logical operation only. Reusing it for a different product or quantity is a client error.
New operation
Use a new key such as order-002. A new payment and a new order can then be created.
14. Postman Testing Checklist
A. Check Eureka
GET http://localhost:8761

Confirm APIGATEWAY, PRODUCTSERVICE, INVENTORYSERVICE, ORDERSERVICE and PAYMENTSERVICE are UP.
B. Create or verify product
GET http://localhost:8080/products/3

C. Add inventory
POST http://localhost:8080/inventory
{
  "productId": 3,
  "availableQuantity": 20
}

D. Check inventory
GET http://localhost:8080/inventory/check?productId=3&quantity=6

E. Test payment directly
POST http://localhost:8080/payments
Header: IdempotencyKey: payment-test-001
{
  "orderReference": 1001,
  "productId": 3,
  "quantity": 6,
  "amount": 600.00
}

