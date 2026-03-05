# Architectural Styles & Patterns

**Master different architectural approaches and know when to use each**

## 🎯 Overview

This module covers major architectural styles, their trade-offs, and when to apply them. Understanding these patterns is essential for staff-level architecture decisions.

## 📚 Architectural Styles Covered

```
02-architectural-styles/
├── layered/              # Traditional N-tier architecture
├── clean-architecture/   # Uncle Bob's approach
├── hexagonal/           # Ports & Adapters
├── onion/               # Onion Architecture
├── microservices/       # Distributed services
└── modular-monolith/    # Modern monolith approach
```

## 🏗️ Style Comparison Matrix

| Aspect | Layered | Clean | Hexagonal | Onion | Microservices | Modular Monolith |
|--------|---------|-------|-----------|-------|---------------|------------------|
| **Complexity** | Low | Medium | Medium | Medium | High | Medium |
| **Testability** | Medium | High | High | High | High | High |
| **Deployment** | Simple | Simple | Simple | Simple | Complex | Simple |
| **Scalability** | Limited | Limited | Limited | Limited | Excellent | Good |
| **Team Size** | Any | Small-Medium | Small-Medium | Small-Medium | Large | Medium-Large |
| **Learning Curve** | Easy | Medium | Medium | Medium | Steep | Medium |
| **Best For** | Simple apps | Clean boundaries | Plugin systems | Domain focus | Scale | Growth |

---

## 1. Layered Architecture (N-Tier)

### Overview
Traditional architecture organizing code into horizontal layers.

### Structure
```
┌─────────────────────────────────────┐
│     Presentation Layer (UI)         │
├─────────────────────────────────────┤
│     Application Layer (Services)    │
├─────────────────────────────────────┤
│     Business Layer (Domain Logic)   │
├─────────────────────────────────────┤
│     Data Access Layer (Repository)  │
├─────────────────────────────────────┤
│     Database                        │
└─────────────────────────────────────┘
```

### Example Implementation

```typescript
// Presentation Layer
class OrderController {
  constructor(private orderService: OrderService) {}
  
  async createOrder(req: Request, res: Response) {
    const order = await this.orderService.createOrder(req.body);
    res.json(order);
  }
}

// Application Layer
class OrderService {
  constructor(
    private orderRepository: OrderRepository,
    private emailService: EmailService
  ) {}
  
  async createOrder(orderDto: OrderDto): Promise<Order> {
    // Validation
    this.validateOrder(orderDto);
    
    // Business logic
    const order = this.buildOrder(orderDto);
    
    // Persistence
    await this.orderRepository.save(order);
    
    // Side effects
    await this.emailService.sendConfirmation(order);
    
    return order;
  }
}

// Business Layer
class Order {
  calculateTotal(): number {
    return this.items.reduce((sum, item) => 
      sum + item.price * item.quantity, 0
    );
  }
}

// Data Access Layer
class OrderRepository {
  async save(order: Order): Promise<void> {
    await db.query('INSERT INTO orders ...', order);
  }
}
```

### Rules
- Each layer can only depend on layers below it
- No skipping layers (UI can't access database directly)
- Data flows down, up, then down again

### ✅ Pros
- Simple to understand
- Good for traditional MVC apps
- Clear separation of concerns
- Well-known pattern

### ❌ Cons
- Tight coupling to database
- Hard to test (requires DB)
- Business logic can leak into layers
- Database-centric design

### When to Use
- Simple CRUD applications
- Traditional web apps
- Teams new to architecture
- Rapid prototypes

---

## 2. Clean Architecture

### Overview
Uncle Bob's architecture emphasizing dependency inversion and testability.

### Structure
```
┌─────────────────────────────────────────────┐
│  External (Frameworks, DB, UI, Devices)    │
│  ┌───────────────────────────────────────┐ │
│  │  Interface Adapters (Controllers,     │ │
│  │  Presenters, Gateways)               │ │
│  │  ┌─────────────────────────────────┐ │ │
│  │  │  Use Cases (Application Logic)  │ │ │
│  │  │  ┌───────────────────────────┐  │ │ │
│  │  │  │  Entities (Business Rules)│  │ │ │
│  │  │  │         (Core Domain)     │  │ │ │
│  │  │  └───────────────────────────┘  │ │ │
│  │  └─────────────────────────────────┘ │ │
│  └───────────────────────────────────────┘ │
└─────────────────────────────────────────────┘
         Dependencies point inward ──►
```

### Example Implementation

```typescript
// ===== ENTITIES (Core Domain) =====
class Order {
  constructor(
    public readonly id: string,
    public items: OrderItem[],
    public status: OrderStatus
  ) {}
  
  addItem(item: OrderItem): void {
    if (this.status !== 'DRAFT') {
      throw new Error('Cannot modify completed order');
    }
    this.items.push(item);
  }
  
  calculateTotal(): number {
    return this.items.reduce((sum, item) => sum + item.subtotal(), 0);
  }
}

// ===== USE CASES (Application Logic) =====
interface OrderRepository {
  save(order: Order): Promise<void>;
  findById(id: string): Promise<Order>;
}

interface EmailGateway {
  sendOrderConfirmation(order: Order): Promise<void>;
}

class CreateOrderUseCase {
  constructor(
    private orderRepo: OrderRepository,
    private emailGateway: EmailGateway
  ) {}
  
  async execute(request: CreateOrderRequest): Promise<CreateOrderResponse> {
    // Create entity
    const order = new Order(
      generateId(),
      request.items.map(i => new OrderItem(i.productId, i.quantity)),
      'DRAFT'
    );
    
    // Validate business rules
    if (order.calculateTotal() > 10000) {
      throw new Error('Order exceeds maximum amount');
    }
    
    // Persist
    await this.orderRepo.save(order);
    
    // Send notification
    await this.emailGateway.sendOrderConfirmation(order);
    
    return new CreateOrderResponse(order.id);
  }
}

// ===== INTERFACE ADAPTERS =====
class OrderController {
  constructor(private createOrder: CreateOrderUseCase) {}
  
  async create(req: Request, res: Response) {
    const request = new CreateOrderRequest(req.body);
    const response = await this.createOrder.execute(request);
    res.json(response);
  }
}

class PostgresOrderRepository implements OrderRepository {
  async save(order: Order): Promise<void> {
    // Database implementation
  }
}

class SendGridEmailGateway implements EmailGateway {
  async sendOrderConfirmation(order: Order): Promise<void> {
    // Email service implementation
  }
}

// ===== DEPENDENCY INJECTION (Main/Composition Root) =====
const orderRepo = new PostgresOrderRepository();
const emailGateway = new SendGridEmailGateway();
const createOrderUseCase = new CreateOrderUseCase(orderRepo, emailGateway);
const orderController = new OrderController(createOrderUseCase);
```

### Key Principles
1. **Dependency Rule**: Source code dependencies point inward
2. **Entity Independence**: Core logic doesn't depend on frameworks
3. **Testability**: Can test without UI, DB, or frameworks
4. **Use Case Focused**: Each use case is explicit

### Project Structure
```
src/
├── domain/
│   └── entities/
│       └── Order.ts
├── application/
│   ├── use-cases/
│   │   └── CreateOrderUseCase.ts
│   └── interfaces/
│       ├── OrderRepository.ts
│       └── EmailGateway.ts
├── infrastructure/
│   ├── database/
│   │   └── PostgresOrderRepository.ts
│   ├── email/
│   │   └── SendGridEmailGateway.ts
│   └── api/
│       └── OrderController.ts
└── main.ts
```

### ✅ Pros
- Highly testable
- Framework independent
- Database independent
- Clear business logic
- Easy to change adapters

### ❌ Cons
- More boilerplate
- More files/abstractions
- Learning curve
- May be overkill for simple apps

### When to Use
- Complex business logic
- Long-lived applications
- Need to change frameworks/DBs
- High test coverage required
- Multiple interfaces (REST, GraphQL, CLI)

---

## 3. Hexagonal Architecture (Ports & Adapters)

### Overview
Business logic at center, surrounded by ports (interfaces) and adapters (implementations).

### Structure
```
        ┌─────────────────────────┐
        │    REST API Adapter     │ ◄─── Primary
        └───────────┬─────────────┘
                    │
        ┌───────────▼─────────────┐
        │      Input Port         │
        │    (Interface)          │
        └───────────┬─────────────┘
                    │
┌───────────────────▼───────────────────┐
│                                       │
│         Domain Logic / Core           │
│                                       │
└───────────┬───────────────────────────┘
            │
┌───────────▼─────────────┐
│    Output Port          │
│   (Interface)           │
└───────────┬─────────────┘
            │
┌───────────▼─────────────┐
│  Database Adapter       │ ◄─── Secondary
└─────────────────────────┘
```

### Example Implementation

```typescript
// ===== DOMAIN (CENTER) =====
class Order {
  // Business logic
}

// ===== PRIMARY PORTS (Driving) =====
interface OrderService {
  createOrder(orderData: OrderData): Promise<Order>;
  getOrder(id: string): Promise<Order>;
}

// ===== SECONDARY PORTS (Driven) =====
interface OrderRepository {
  save(order: Order): Promise<void>;
  findById(id: string): Promise<Order>;
}

interface NotificationService {
  notify(message: string): Promise<void>;
}

// ===== DOMAIN SERVICE (Implements Primary Port) =====
class OrderServiceImpl implements OrderService {
  constructor(
    private orderRepo: OrderRepository,
    private notificationService: NotificationService
  ) {}
  
  async createOrder(orderData: OrderData): Promise<Order> {
    const order = new Order(orderData);
    await this.orderRepo.save(order);
    await this.notificationService.notify(`Order ${order.id} created`);
    return order;
  }
}

// ===== PRIMARY ADAPTERS (Driving) =====
// REST Adapter
class RestOrderController {
  constructor(private orderService: OrderService) {}
  
  async handleCreateOrder(req: Request, res: Response) {
    const order = await this.orderService.createOrder(req.body);
    res.json(order);
  }
}

// GraphQL Adapter
class GraphQLOrderResolver {
  constructor(private orderService: OrderService) {}
  
  @Mutation()
  async createOrder(@Args() orderData: OrderData) {
    return this.orderService.createOrder(orderData);
  }
}

// CLI Adapter
class CLIOrderHandler {
  constructor(private orderService: OrderService) {}
  
  async handleCommand(args: string[]) {
    const orderData = this.parseArgs(args);
    const order = await this.orderService.createOrder(orderData);
    console.log(`Order created: ${order.id}`);
  }
}

// ===== SECONDARY ADAPTERS (Driven) =====
// Database Adapter
class PostgresOrderRepository implements OrderRepository {
  async save(order: Order): Promise<void> {
    // Postgres implementation
  }
}

class MongoOrderRepository implements OrderRepository {
  async save(order: Order): Promise<void> {
    // MongoDB implementation
  }
}

// Notification Adapters
class EmailNotificationService implements NotificationService {
  async notify(message: string): Promise<void> {
    // Send email
  }
}

class SlackNotificationService implements NotificationService {
  async notify(message: string): Promise<void> {
    // Send Slack message
  }
}
```

### Key Concepts
- **Primary Ports**: How outside world uses your app (input)
- **Secondary Ports**: How your app uses outside world (output)
- **Primary Adapters**: HTTP, GraphQL, CLI, Tests
- **Secondary Adapters**: Database, Email, Message Queue

### ✅ Pros
- Easy to swap adapters
- Perfect for testing (mock adapters)
- Technology agnostic
- Multiple interfaces easily supported
- Clear boundaries

### ❌ Cons
- Many interfaces/abstractions
- Can be over-engineered
- Requires discipline

### When to Use
- Need multiple interfaces (REST + GraphQL + CLI)
- Want ultimate testability
- Technology might change
- Plugin architectures
- Microservices

---

## 4. Onion Architecture

### Overview
Similar to Clean Architecture, explicitly shows dependency flow toward domain.

### Structure
```
┌────────────────────────────────────────┐
│   Infrastructure (DB, External APIs)   │
│ ┌────────────────────────────────────┐ │
│ │   Application Services (Use Cases) │ │
│ │ ┌────────────────────────────────┐ │ │
│ │ │  Domain Services               │ │ │
│ │ │ ┌────────────────────────────┐ │ │ │
│ │ │ │   Domain Model (Entities)  │ │ │ │
│ │ │ └────────────────────────────┘ │ │ │
│ │ └────────────────────────────────┘ │ │
│ └────────────────────────────────────┘ │
└────────────────────────────────────────┘
     All dependencies point inward →
```

### Layers
1. **Domain Model** (Center): Entities, value objects
2. **Domain Services**: Business logic spanning entities
3. **Application Services**: Use cases, orchestration
4. **Infrastructure**: DB, APIs, frameworks

### Example

```typescript
// ===== LAYER 1: Domain Model =====
class Product {
  constructor(
    public readonly id: string,
    public name: string,
    public price: Money
  ) {}
}

class Money {
  constructor(
    public readonly amount: number,
    public readonly currency: string
  ) {}
}

// ===== LAYER 2: Domain Services =====
class PricingService {
  calculateDiscount(product: Product, customer: Customer): Money {
    // Business rule: VIP customers get 10% off
    if (customer.isVIP) {
      return new Money(
        product.price.amount * 0.9,
        product.price.currency
      );
    }
    return product.price;
  }
}

// ===== LAYER 3: Application Services =====
interface ProductRepository {
  findById(id: string): Promise<Product>;
}

class GetProductPriceUseCase {
  constructor(
    private productRepo: ProductRepository,
    private pricingService: PricingService
  ) {}
  
  async execute(productId: string, customerId: string): Promise<Money> {
    const product = await this.productRepo.findById(productId);
    const customer = await this.customerRepo.findById(customerId);
    return this.pricingService.calculateDiscount(product, customer);
  }
}

// ===== LAYER 4: Infrastructure =====
class SqlProductRepository implements ProductRepository {
  async findById(id: string): Promise<Product> {
    // Database query
  }
}
```

### ✅ Pros
- Clear dependency direction
- Domain-centric
- Testable
- Framework independent

### ❌ Cons
- Similar to clean architecture (choose one)
- Learning curve
- More abstractions

### When to Use
- Same as Clean Architecture
- Prefer explicit layer visualization
- Domain-driven design

---

## 5. Microservices Architecture

### Overview
Distributed system of independent, deployable services.

### Structure
```
┌──────────┐    ┌──────────┐    ┌──────────┐
│ Order    │───▶│ Payment  │───▶│ Shipping │
│ Service  │    │ Service  │    │ Service  │
└──────────┘    └──────────┘    └──────────┘
     │               │                │
     ▼               ▼                ▼
┌──────────┐    ┌──────────┐    ┌──────────┐
│ Order DB │    │  Pay DB  │    │ Ship DB  │
└──────────┘    └──────────┘    └──────────┘
```

### Key Patterns

#### Service Per Bounded ​Context
```typescript
// Order Service
class OrderService {
  async createOrder(order: OrderDto) {
    // Save order
    await this.orderRepo.save(order);
    
    // Publish event
    await this.eventBus.publish(new OrderCreated(order.id));
  }
}

// Payment Service (separate deployment)
class PaymentService {
  @EventHandler(OrderCreated)
  async handleOrderCreated(event: OrderCreated) {
    // Process payment
    const payment = await this.processPayment(event.orderId);
    await this.eventBus.publish(new PaymentProcessed(payment.id));
  }
}
```

#### API Gateway
```typescript
class APIGateway {
  constructor(
    private orderService: OrderServiceClient,
    private paymentService: PaymentServiceClient,
    private shippingService: ShippingServiceClient
  ) {}
  
  async getOrderDetails(orderId: string) {
    const [order, payment, shipping] = await Promise.all([
      this.orderService.getOrder(orderId),
      this.paymentService.getPayment(orderId),
      this.shippingService.getShipping(orderId)
    ]);
    
    return { order, payment, shipping };
  }
}
```

###✅ Pros
- Independent scaling
- Technology diversity
- Team autonomy
- Fault isolation
- Independent deployment

### ❌ Cons
- Distributed system complexity
- Network latency
- Data consistency challenges
- Harder to debug
- Operational overhead
- Testing complexity

### When to Use
- Large teams (>50 engineers)
- Different scaling needs per component
- Need for polyglot persistence
- Independent deployment required
- Organizational scaling

---

## 6. Modular Monolith

### Overview
Single deployment with strong module boundaries.

### Structure
```
Single Deployment
┌────────────────────────────────────────┐
│  ┌──────────┐  ┌──────────┐  ┌───────┐│
│  │  Order   │  │ Payment  │  │Shipping││
│  │  Module  │  │  Module  │  │ Module ││
│  └────┬─────┘  └────┬─────┘  └───┬───┘│
│       │             │              │   │
│       └─────────────┴──────────────┘   │
│                Shared DB               │
└────────────────────────────────────────┘
```

### Example

```typescript
// Module structure
src/
├── modules/
│   ├── order/
│   │   ├── domain/
│   │   ├── application/
│   │   ├── infrastructure/
│   │   └── api/
│   ├── payment/
│   │   └── ...
│   └── shipping/
│       └── ...
└── shared/
    └── kernel/

// Order Module
export class OrderModule {
  private orderService: OrderService;
  
  // Public API (Interface)
  public getOrderService(): IOrderService {
    return this.orderService;
  }
  
  // Internal (not exported)
  private orderRepository: OrderRepository;
}

// Payment Module depends on Order through interface
class PaymentService {
  constructor(private orderService: IOrderService) {} // Interface only!
  
  async processPayment(orderId: string) {
    const order = await this.orderService.getOrder(orderId);
    // Process payment
  }
}
```

### Module Rules
1. Modules only communicate through defined interfaces
2. No direct database access across modules
3. Async communication preferred (events)
4. Can be extracted to microservices later

### ✅ Pros
- Simpler than microservices
- Single deployment
- Easy refactoring
- Module boundaries enforced
- Can evolve to microservices
- Good performance

### ❌ Cons
- Requires discipline (boundaries)
- Shared database challenges
- Scales as one unit
- All in one tech stack

### When to Use
- Starting new projects
- Medium-sized teams
- Uncertain scaling needs
- Want microservice benefits without complexity
- Path to microservices

---

## 🎯 Decision Framework

### Choose Layered When:
- Simple CRUD app
- Small team
- Rapid prototype
- Traditional web app

### Choose Clean/Hexagonal/Onion When:
- Complex business logic
- High test coverage needed
- Framework might change
- Long-lived application

### Choose Microservices When:
- Large organization (>50 devs)
- Independent scaling needed
- Team autonomy important
- Already successful modular monolith

### Choose Modular Monolith When:
- Starting fresh
- Medium team
- Want flexibility
- Unsure about scale

## 📖 Resources

### Books
- **Clean Architecture** - Robert Martin
- **Building Microservices** - Sam Newman
- **Modular Monoliths** - Kamil Grzybek
- **Patterns of Enterprise Application Architecture** - Martin Fowler

### Articles
- [The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [Hexagonal Architecture](https://alistair.cockburn.us/hexagonal-architecture/)
- [Modular Monolith Primer](https://www.kamilgrzybek.com/design/modular-monolith-primer/)

---

**Choose the simplest architecture that solves your problem. You can always evolve later.** 🏗️
