# Enterprise Application Patterns

**Master Martin Fowler's enterprise patterns for business applications**

Patterns specifically designed for enterprise applications with complex business logic and data access needs.

## 🎯 Overview

These patterns complement DDD and design patterns, focusing on:
- **Data access** strategies
- **Business logic** organization
- **Domain model** patterns
- **Distribution** strategies

## 📚 Pattern Categories

### Data Source Architectural Patterns
- Repository
- Data Mapper
- Active Record
- Table Data Gateway

### Domain Logic Patterns
- Transaction Script
- Domain Model
- Service Layer

### Object-Relational Behavioral Patterns
- Unit of Work
- Identity Map
- Lazy Load

### Object-Relational Structural Patterns
- Identity Field
- Foreign Key Mapping
- Association Table Mapping

---

## 🗄️ DATA ACCESS PATTERNS

### Repository Pattern
**Problem**: Abstract data access so domain doesn't depend on database

**Solution**: Collection-like interface for aggregate access

```typescript
// Domain entity
class Order {
  constructor(
    public readonly id: string,
    public customerId: string,
    public items: OrderItem[],
    public status: OrderStatus
  ) {}
}

// Repository interface (in domain layer)
interface OrderRepository {
  findById(id: string): Promise<Order | null>;
  findByCustomer(customerId: string): Promise<Order[]>;
  save(order: Order): Promise<void>;
  delete(order: Order): Promise<void>;
}

// Implementation (in infrastructure layer)
class PostgresOrderRepository implements OrderRepository {
  async findById(id: string): Promise<Order | null> {
    const row = await db.query(
      'SELECT * FROM orders WHERE id = $1',
      [id]
    );
    
    if (!row) return null;
    
    return this.mapToEntity(row);
  }
  
  async findByCustomer(customerId: string): Promise<Order[]> {
    const rows = await db.query(
      'SELECT * FROM orders WHERE customer_id = $1',
      [customerId]
    );
    
    return rows.map(row => this.mapToEntity(row));
  }
  
  async save(order: Order): Promise<void> {
    await db.query(
      `INSERT INTO orders (id, customer_id, status) 
       VALUES ($1, $2, $3)
       ON CONFLICT (id) DO UPDATE SET status = $3`,
      [order.id, order.customerId, order.status]
    );
    
    // Save order items...
  }
  
  private mapToEntity(row: any): Order {
    return new Order(
      row.id,
      row.customer_id,
      [], // Load items separately
      row.status
    );
  }
}

// Usage
class OrderService {
  constructor(private orderRepo: OrderRepository) {}
  
  async getOrder(id: string): Promise<Order> {
    const order = await this.orderRepo.findById(id);
    if (!order) throw new Error('Order not found');
    return order;
  }
}
```

**Key Points**:
- Repository per aggregate root only
- Collection-like interface (find, save, delete)
- Domain doesn't know about database
- Easy to test with in-memory implementation

---

### Unit of Work
**Problem**: Track changes and commit them as a single transaction

**Solution**: Maintain list of affected objects and coordinated commit

```typescript
class UnitOfWork {
  private newObjects: Set<any> = new Set();
  private dirtyObjects: Set<any> = new Set();
  private removedObjects: Set<any> = new Set();
  
  registerNew(entity: any): void {
    if (this.removedObjects.has(entity)) {
      throw new Error('Cannot register removed entity as new');
    }
    if (!this.dirtyObjects.has(entity)) {
      this.newObjects.add(entity);
    }
  }
  
  registerDirty(entity: any): void {
    if (!this.removedObjects.has(entity) && !this.newObjects.has(entity)) {
      this.dirtyObjects.add(entity);
    }
  }
  
  registerRemoved(entity: any): void {
    if (this.newObjects.has(entity)) {
      this.newObjects.delete(entity);
      return;
    }
    this.dirtyObjects.delete(entity);
    this.removedObjects.add(entity);
  }
  
  async commit(): Promise<void> {
    const transaction = await db.beginTransaction();
    
    try {
      // Insert new objects
      for (const obj of this.newObjects) {
        await this.insertNew(obj, transaction);
      }
      
      // Update dirty objects
      for (const obj of this.dirtyObjects) {
        await this.updateDirty(obj, transaction);
      }
      
      // Delete removed objects
      for (const obj of this.removedObjects) {
        await this.deleteRemoved(obj, transaction);
      }
      
      await transaction.commit();
      this.clear();
    } catch (error) {
      await transaction.rollback();
      throw error;
    }
  }
  
  private clear(): void {
    this.newObjects.clear();
    this.dirtyObjects.clear();
    this.removedObjects.clear();
  }
}

// Usage
const uow = new UnitOfWork();

const order1 = new Order('1', 'customer1', [], 'pending');
const order2 = new Order('2', 'customer2', [], 'pending');

uow.registerNew(order1);
uow.registerNew(order2);

order1.status = 'confirmed';
uow.registerDirty(order1);

await uow.commit(); // Single transaction for all changes
```

**When to Use**: Multiple changes should succeed or fail together

---

### Specification Pattern
**Problem**: Business rules become complex queries scattered everywhere

**Solution**: Encapsulate business rules as composable specifications

```typescript
// Specification interface
interface Specification<T> {
  isSatisfiedBy(candidate: T): boolean;
  and(other: Specification<T>): Specification<T>;
  or(other: Specification<T>): Specification<T>;
  not(): Specification<T>;
}

// Base specification
abstract class CompositeSpecification<T> implements Specification<T> {
  abstract isSatisfiedBy(candidate: T): boolean;
  
  and(other: Specification<T>): Specification<T> {
    return new AndSpecification(this, other);
  }
  
  or(other: Specification<T>): Specification<T> {
    return new OrSpecification(this, other);
  }
  
  not(): Specification<T> {
    return new NotSpecification(this);
  }
}

// Composite specifications
class AndSpecification<T> extends CompositeSpecification<T> {
  constructor(
    private left: Specification<T>,
    private right: Specification<T>
  ) {
    super();
  }
  
  isSatisfiedBy(candidate: T): boolean {
    return this.left.isSatisfiedBy(candidate) && 
           this.right.isSatisfiedBy(candidate);
  }
}

class OrSpecification<T> extends CompositeSpecification<T> {
  constructor(
    private left: Specification<T>,
    private right: Specification<T>
  ) {
    super();
  }
  
  isSatisfiedBy(candidate: T): boolean {
    return this.left.isSatisfiedBy(candidate) || 
           this.right.isSatisfiedBy(candidate);
  }
}

class NotSpecification<T> extends CompositeSpecification<T> {
  constructor(private spec: Specification<T>) {
    super();
  }
  
  isSatisfiedBy(candidate: T): boolean {
    return !this.spec.isSatisfiedBy(candidate);
  }
}

// Domain-specific specifications
class Product {
  constructor(
    public name: string,
    public price: number,
    public inStock: boolean,
    public category: string
  ) {}
}

class PriceUnderSpecification extends CompositeSpecification<Product> {
  constructor(private maxPrice: number) {
    super();
  }
  
  isSatisfiedBy(product: Product): boolean {
    return product.price < this.maxPrice;
  }
}

class InStockSpecification extends CompositeSpecification<Product> {
  isSatisfiedBy(product: Product): boolean {
    return product.inStock;
  }
}

class CategorySpecification extends CompositeSpecification<Product> {
  constructor(private category: string) {
    super();
  }
  
  isSatisfiedBy(product: Product): boolean {
    return product.category === this.category;
  }
}

// Usage
const products: Product[] = [
  new Product('Laptop', 1200, true, 'electronics'),
  new Product('Mouse', 25, true, 'electronics'),
  new Product('Desk', 300, false, 'furniture'),
  new Product('Chair', 150, true, 'furniture'),
];

// Compose specifications
const affordableInStockElectronics = new PriceUnderSpecification(1000)
  .and(new InStockSpecification())
  .and(new CategorySpecification('electronics'));

const results = products.filter(p => 
  affordableInStockElectronics.isSatisfiedBy(p)
);

console.log(results); // [Mouse]

// Can also use for repository queries
interface ProductRepository {
  find(spec: Specification<Product>): Promise<Product[]>;
}
```

**When to Use**: Complex business rules, query building, validation

---

### Service Layer Pattern
**Problem**: Where to put application logic that doesn't belong in domain?

**Solution**: Define application boundary with service layer

```typescript
// Domain entities
class Order {
  constructor(
    public id: string,
    public customerId: string,
    public items: OrderItem[],
    public status: 'pending' | 'confirmed' | 'shipped'
  ) {}
}

// Repositories (data access)
interface OrderRepository {
  save(order: Order): Promise<void>;
  findById(id: string): Promise<Order>;
}

interface CustomerRepository {
  findById(id: string): Promise<Customer>;
}

// Domain services
class PricingService {
  calculateTotal(order: Order): number {
    return order.items.reduce((sum, item) => sum + item.subtotal, 0);
  }
}

// Application service (Service Layer)
class OrderApplicationService {
  constructor(
    private orderRepo: OrderRepository,
    private customerRepo: CustomerRepository,
    private pricingService: PricingService,
    private emailService: EmailService,
    private paymentGateway: PaymentGateway
  ) {}
  
  async placeOrder(orderDto: PlaceOrderDto): Promise<string> {
    // Begin transaction
    const transaction = await db.beginTransaction();
    
    try {
      // Validate customer
      const customer = await this.customerRepo.findById(orderDto.customerId);
      if (!customer) {
        throw new Error('Customer not found');
      }
      
      // Create order
      const order = new Order(
        generateId(),
        orderDto.customerId,
        orderDto.items,
        'pending'
      );
      
      // Business logic (delegate to domain)
      const total = this.pricingService.calculateTotal(order);
      
      // Process payment (external service)
      const payment = await this.paymentGateway.charge(customer, total);
      
      // Update order status
      order.status = 'confirmed';
      
      // Save
      await this.orderRepo.save(order);
      
      // Send notification (external service)
      await this.emailService.sendOrderConfirmation(customer.email, order);
      
      await transaction.commit();
      
      return order.id;
    } catch (error) {
      await transaction.rollback();
      throw error;
    }
  }
  
  async getOrderDetails(orderId: string): Promise<OrderDetailsDto> {
    const order = await this.orderRepo.findById(orderId);
    if (!order) {
      throw new Error('Order not found');
    }
    
    // Map to DTO
    return new OrderDetailsDto(order);
  }
}

// DTO (Data Transfer Object)
class PlaceOrderDto {
  constructor(
    public customerId: string,
    public items: OrderItemDto[]
  ) {}
}

class OrderDetailsDto {
  constructor(order: Order) {
    // Map entity to DTO
  }
}
```

**Service Layer Responsibilities**:
- Transaction management
- Coordinate domain objects
- Call external services
- Security/authorization
- DTO transformation

**What NOT to put in Service Layer**:
- Business rules (goes in domain)
- Data access logic (goes in repositories)
- Presentation logic (goes in controllers)

---

### Anti-Corruption Layer (ACL)
**Problem**: External system has different model, don't want it to corrupt yours

**Solution**: Translation layer between your domain and external system

```typescript
// Your domain model
class Customer {
  constructor(
    public id: CustomerId,
    public name: string,
    public email: Email,
    public address: Address
  ) {}
}

// External CRM system (legacy, bad model)
interface LegacyCRMClient {
  getCustomerData(externalId: string): Promise<{
    cust_id: string;
    full_name: string;
    email_address: string;
    street_addr: string;
    city_name: string;
    zip_code: string;
  }>;
}

// Anti-Corruption Layer
class CRMAdapter {
  constructor(private crmClient: LegacyCRMClient) {}
  
  async getCustomer(customerId: CustomerId): Promise<Customer> {
    // Get data from legacy system
    const external = await this.crmClient.getCustomerData(customerId.value);
    
    // Translate to our domain model
    return new Customer(
      customerId,
      external.full_name,
      new Email(external.email_address),
      new Address(
        external.street_addr,
        external.city_name,
        external.zip_code
      )
    );
  }
}

// Usage in service
class OrderService {
  constructor(
    private crmAdapter: CRMAdapter // Use adapter, not direct CRM client
  ) {}
  
  async createOrder(customerId: CustomerId): Promise<Order> {
    // Get customer through ACL
    const customer = await this.crmAdapter.getCustomer(customerId);
    
    // Our clean domain model is protected from legacy system
    return new Order(customer);
  }
}
```

**When to Use**: 
- Integrating with legacy systems
- Third-party APIs with poor design
- Different bounded contexts
- Prevent external changes from affecting your domain

---

## 🎯 Pattern Combinations

### Repository + Unit of Work
```typescript
class OrderService {
  constructor(
    private orderRepo: OrderRepository,
    private productRepo: ProductRepository,
    private uow: UnitOfWork
  ) {}
  
  async processOrder(orderId: string): Promise<void> {
    const order = await this.orderRepo.findById(orderId);
    
    for (const item of order.items) {
      const product = await this.productRepo.findById(item.productId);
      product.reduceStock(item.quantity);
      this.uow.registerDirty(product);
    }
    
    order.status = 'confirmed';
    this.uow.registerDirty(order);
    
    await this.uow.commit(); // Single transaction
  }
}
```

### Service Layer + Specification + Repository
```typescript
class ProductService {
  constructor(private productRepo: ProductRepository) {}
  
  async getAffordableInStockProducts(maxPrice: number): Promise<Product[]> {
    const spec = new PriceUnderSpecification(maxPrice)
      .and(new InStockSpecification());
    
    return this.productRepo.find(spec);
  }
}
```

---

## 📖 Essential Reading

**Books**:
- **Patterns of Enterprise Application Architecture** - Martin Fowler (Must read!)
- **Domain-Driven Design** - Eric Evans (Complements these patterns)
- **Enterprise Integration Patterns** - Hohpe & Woolf

**Articles**:
- [Repository Pattern](https://martinfowler.com/eaaCatalog/repository.html) - Fowler
- [Unit of Work](https://martinfowler.com/eaaCatalog/unitOfWork.html) - Fowler
- [Service Layer](https://martinfowler.com/eaaCatalog/serviceLayer.html) - Fowler

---

## 🎓 Quick Reference

| Pattern | Purpose | Use When |
|---------|---------|----------|
| **Repository** | Abstract data access | Domain shouldn't know DB |
| **Unit of Work** | Track changes | Multiple changes as transaction |
| **Specification** | Encapsulate rules | Complex queries, business rules |
| **Service Layer** | Application boundary | Orchestrate use cases |
| **ACL** | Translate external models | Protect domain from external systems |
| **Data Mapper** | Map DB ↔ objects | Keep domain DB-agnostic |
| **Identity Map** | Ensure one instance | Consistency within transaction |

---

**Combine these with DDD and architectural patterns for robust enterprise systems.** 🏢
