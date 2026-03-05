# Domain-Driven Design (DDD)

**Master strategic and tactical DDD patterns for complex domains**

Domain-Driven Design is an approach to software development that emphasizes collaboration between technical and domain experts to create software that accurately models complex business domains.

## 🎯 What You'll Learn

- **Strategic DDD**: Bounded contexts, context mapping, ubiquitous language
- **Tactical DDD**: Entities, value objects, aggregates, domain events
- **Event Storming**: Collaborative modeling technique
- **Real Implementation**: Production-ready DDD services

## 📚 Core Concepts

### Strategic Design (The Big Picture)

#### 1. Ubiquitous Language
A shared language between developers and domain experts used consistently in code, conversations, and documentation.

**Example**: In e-commerce:
- ❌ "User", "Record", "Data" (generic terms)
- ✅ "Customer", "Order", "ShoppingCart" (domain terms)

#### 2. Bounded Context
A clear boundary within which a domain model is defined and applicable. Same term can mean different things in different contexts.

**Example**:
```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  Sales Context  │     │ Shipping Context│     │ Support Context │
│                 │     │                 │     │                 │
│  Customer:      │     │  Customer:      │     │  Customer:      │
│  - Name         │     │  - Address      │     │  - Email        │
│  - CreditLimit  │     │  - PhoneNumber  │     │  - TicketCount  │
│  - OrderHistory │     │  - DeliveryPrefs│     │  - SatisfScore  │
└─────────────────┘     └─────────────────┘     └─────────────────┘
```

#### 3. Context Mapping
Defines relationships between bounded contexts.

**Patterns**:
- **Shared Kernel**: Two contexts share a common model subset
- **Customer/Supplier**: Downstream depends on upstream
- **Anti-Corruption Layer**: Translate between contexts
- **Open Host Service**: Public API for other contexts
- **Published Language**: Shared format (e.g., JSON schema)
- **Conformist**: Downstream conforms to upstream model
- **Separate Ways**: No integration needed

### Tactical Design (The Building Blocks)

#### 4. Entities
Objects with identity that persists over time.

```typescript
class Order {
  constructor(
    private readonly id: OrderId,  // Identity
    private customerId: CustomerId,
    private items: OrderItem[],
    private status: OrderStatus
  ) {}
  
  // Business logic methods
  addItem(item: OrderItem): void {
    if (this.status !== OrderStatus.Draft) {
      throw new Error('Cannot modify submitted order');
    }
    this.items.push(item);
  }
  
  // Equality based on ID, not attributes
  equals(other: Order): boolean {
    return this.id.equals(other.id);
  }
}
```

#### 5. Value Objects
Immutable objects defined by their attributes, not identity.

```typescript
class Money {
  constructor(
    private readonly amount: number,
    private readonly currency: string
  ) {
    if (amount < 0) throw new Error('Amount cannot be negative');
  }
  
  add(other: Money): Money {
    if (this.currency !== other.currency) {
      throw new Error('Cannot add different currencies');
    }
    return new Money(this.amount + other.amount, this.currency);
  }
  
  // Equality based on attributes
  equals(other: Money): boolean {
    return this.amount === other.amount && 
           this.currency === other.currency;
  }
}

class Address {
  constructor(
    readonly street: string,
    readonly city: string,
    readonly zipCode: string,
    readonly country: string
  ) {}
}
```

#### 6. Aggregates
Cluster of entities/value objects with a root entity that enforces invariants.

```typescript
// Order is the Aggregate Root
class Order {
  private items: OrderItem[] = [];
  private readonly id: OrderId;
  
  // Enforces invariant: order total matches sum of items
  addItem(product: Product, quantity: number): void {
    const item = new OrderItem(product, quantity);
    this.items.push(item);
    this.recalculateTotal();
  }
  
  // Only access items through Order (the root)
  getItems(): readonly OrderItem[] {
    return this.items;
  }
}

// OrderItem is part of the aggregate, not accessed directly
class OrderItem {
  constructor(
    readonly product: Product,
    readonly quantity: number
  ) {}
}

// ❌ BAD: Accessing item directly bypasses invariants
orderItem.changeQuantity(100);

// ✅ GOOD: All changes go through aggregate root
order.updateItemQuantity(itemId, 100);
```

**Aggregate Design Rules**:
1. Keep aggregates small
2. Reference other aggregates by ID only
3. One transaction = one aggregate
4. Use eventual consistency between aggregates

#### 7. Domain Events
Something that happened in the domain that domain experts care about.

```typescript
class OrderPlaced {
  constructor(
    readonly orderId: OrderId,
    readonly customerId: CustomerId,
    readonly orderTotal: Money,
    readonly occurredAt: Date
  ) {}
}

class Order {
  private domainEvents: DomainEvent[] = [];
  
  place(): void {
    if (this.items.length === 0) {
      throw new Error('Cannot place empty order');
    }
    
    this.status = OrderStatus.Placed;
    this.placedAt = new Date();
    
    // Record event
    this.domainEvents.push(
      new OrderPlaced(this.id, this.customerId, this.total, new Date())
    );
  }
  
  getDomainEvents(): DomainEvent[] {
    return this.domainEvents;
  }
}
```

#### 8. Domain Services
Operations that don't naturally fit in entities or value objects.

```typescript
class PricingService {
  calculateOrderTotal(
    order: Order,
    customer: Customer,
    promotions: Promotion[]
  ): Money {
    let total = order.getSubtotal();
    
    // Apply customer tier discount
    total = this.applyCustomerDiscount(total, customer);
    
    // Apply promotions
    for (const promo of promotions) {
      total = promo.apply(total);
    }
    
    return total;
  }
}
```

#### 9. Repositories
Abstraction for aggregate persistence.

```typescript
interface OrderRepository {
  findById(id: OrderId): Promise<Order | null>;
  save(order: Order): Promise<void>;
  findByCustomer(customerId: CustomerId): Promise<Order[]>;
}

// Implementation is in infrastructure layer
class PostgresOrderRepository implements OrderRepository {
  async findById(id: OrderId): Promise<Order | null> {
    // Database access
  }
  
  async save(order: Order): Promise<void> {
    // Save aggregate
    // Publish domain events
  }
}
```

#### 10. Factories
Complex object creation logic.

```typescript
class OrderFactory {
  createFromCart(cart: ShoppingCart, customer: Customer): Order {
    const order = new Order(
      OrderId.generate(),
      customer.id
    );
    
    for (const cartItem of cart.items) {
      order.addItem(cartItem.product, cartItem.quantity);
    }
    
    order.setShippingAddress(customer.defaultAddress);
    
    return order;
  }
}
```

## 🗺️ Module Structure

```
01-ddd/
├── bounded-contexts/
│   ├── README.md                    # Strategic design guide
│   ├── context-mapping.md           # Integration patterns
│   ├── examples/
│   │   ├── e-commerce-contexts.md
│   │   ├── banking-contexts.md
│   │   └── saas-contexts.md
│   └── exercises/
│       ├── 01-identify-contexts.md
│       └── 02-create-context-map.md
│
├── aggregates/
│   ├── README.md                    # Aggregate design guide
│   ├── design-rules.md              # Best practices
│   ├── examples/
│   │   ├── order-aggregate.ts
│   │   ├── account-aggregate.ts
│   │   └── inventory-aggregate.ts
│   └── exercises/
│       ├── 01-model-order.md
│       └── 02-enforce-invariants.md
│
├── event-storming/
│   ├── README.md                    # Facilitation guide
│   ├── workshop-template.md
│   ├── examples/
│   │   ├── e-commerce-storm.md
│   │   └── hotel-booking-storm.md
│   └── exercises/
│       └── 01-run-event-storm.md
│
├── case-studies/
│   ├── e-commerce/                  # Full DDD implementation
│   │   ├── README.md
│   │   ├── bounded-contexts.md
│   │   ├── src/
│   │   └── docs/
│   ├── banking/
│   │   └── README.md
│   └── logistics/
│       └── README.md
│
└── templates/
    ├── aggregate-template.ts
    ├── value-object-template.ts
    ├── domain-event-template.ts
    └── repository-template.ts
```

## 🎓 Learning Exercises

### Exercise 1: Identify Bounded Contexts
**Goal**: Find natural boundaries in a monolithic system

**Scenario**: You have an e-commerce monolith with:
- User accounts
- Product catalog
- Shopping cart
- Orders
- Payments
- Shipping
- Customer support
- Reviews

**Tasks**:
1. Identify 4-6 bounded contexts
2. Define what "Customer" means in each context
3. Draw a context map showing relationships
4. Identify anti-corruption layers needed

**Deliverable**: Context map diagram + descriptions

### Exercise 2: Design an Aggregate
**Goal**: Model Order aggregate with proper boundaries

**Requirements**:
- Order has items, shipping address, billing address
- Items have product reference, quantity, price
- Order total must always match sum of items
- Can't modify order after it's placed
- Maximum 100 items per order

**Tasks**:
1. Identify aggregate root
2. Define entities vs value objects
3. Implement invariant enforcement
4. Add business methods
5. Write unit tests

**Deliverable**: Fully implemented Order aggregate

### Exercise 3: Event Storming Workshop
**Goal**: Model a complete domain using event storming

**Scenario**: Model a hotel booking system

**Tasks**:
1. Identify domain events (orange stickies)
2. Add commands (blue stickies)
3. Identify aggregates (yellow stickies)
4. Find bounded contexts (large pink boundaries)
5. Document the model

**Deliverable**: Event storm photo + documentation

### Exercise 4: Implement Value Objects
**Goal**: Practice immutability and validation

**Tasks**:
Create value objects for:
- Money (amount + currency)
- Email (with validation)
- PhoneNumber (with formatting)
- DateRange (with validation)

**Deliverable**: Complete value object implementations with tests

### Exercise 5: Build Complete Service
**Goal**: Apply all DDD concepts

**Scenario**: Build order management service

**Requirements**:
- Orders, customers, products bounded context
- Proper aggregates with invariants
- Domain events
- Repositories
- Application services

**Deliverable**: Production-ready service with documentation

## 📖 Essential Reading

### Books (In Order)
1. **Domain-Driven Design Distilled** - Vaughn Vernon (Start here!)
2. **Domain-Driven Design** - Eric Evans (The blue book)
3. **Implementing Domain-Driven Design** - Vaughn Vernon (The red book)
4. **Patterns, Principles, and Practices of DDD** - Scott Millett

### Articles
- [DDD Reference](https://www.domainlanguage.com/ddd/reference/) - Quick guide
- [Aggregate Design Canvas](https://github.com/ddd-crew/aggregate-design-canvas)
- [Context Mapping](https://github.com/ddd-crew/context-mapping)

### Videos
- Eric Evans - "What I've learned about DDD since the book"
- Vaughn Vernon - "Effective Aggregate Design"
- Alberto Brandolini - "Event Storming"

## 🎯 When to Use DDD

### ✅ Good Fit
- Complex business logic
- Lots of business rules and invariants
- Collaboration with domain experts
- Long-lived systems
- Core domains (not generic subdomains)

### ❌ Poor Fit
- CRUD applications
- Simple data transformations
- Short-lived projects
- No domain experts available
- Generic supporting systems

## 💡 Common Mistakes

### 1. Anemic Domain Model
**Problem**: Entities are just data holders, logic in services

```typescript
// ❌ BAD: Anemic model
class Order {
  items: OrderItem[];
  total: number;
  status: string;
}

class OrderService {
  addItem(order: Order, item: OrderItem) {
    order.items.push(item);
    order.total = this.calculateTotal(order);
  }
}

// ✅ GOOD: Rich domain model
class Order {
  private items: OrderItem[];
  
  addItem(item: OrderItem): void {
    this.items.push(item);
    this.recalculateTotal();
  }
}
```

### 2. Large Aggregates
**Problem**: Aggregates that encompass too much

```typescript
// ❌ BAD: Order contains everything
class Order {
  customer: Customer;  // Full entity
  products: Product[]; // Full entities
  shipments: Shipment[];
  payments: Payment[];
}

// ✅ GOOD: Reference by ID
class Order {
  customerId: CustomerId;
  items: OrderItem[];  // Product ID + quantity
}
```

### 3. Shared Aggregates
**Problem**: Multiple contexts share same aggregate

```typescript
// ❌ BAD: Same Order used in Sales and Fulfillment

// ✅ GOOD: Separate models
// Sales context
class SalesOrder { 
  /* sales concerns */ 
}

// Fulfillment context
class FulfillmentOrder { 
  /* fulfillment concerns */ 
}
```

### 4. Technical Terms in Domain
**Problem**: Using database/technical terms instead of business terms

```typescript
// ❌ BAD
class UserEntity {
  persist()
  findByPrimaryKey()
}

// ✅ GOOD
class Customer {
  register()
  findByEmail()
}
```

## 🚀 Quick Start

### Week 1: Basics
1. Read DDD Distilled (Vaughn Vernon)
2. Study bounded contexts examples
3. Complete Exercise 1

### Week 2: Tactical Patterns
1. Study entities, value objects, aggregates
2. Complete Exercises 2 and 4
3. Review examples

### Week 3: Event Storming
1. Learn event storming technique
2. Complete Exercise 3
3. Model your own domain

### Week 4: Implementation
1. Complete Exercise 5
2. Apply to real project
3. Document decisions in ADRs

## 🔗 Next Steps

After mastering DDD:
1. **Clean Architecture** - How to structure DDD code
2. **Event Sourcing** - Alternative persistence for aggregates
3. **CQRS** - Separate read and write models
4. **Microservices** - Implement bounded contexts as services

---

**Remember**: DDD is not about code patterns. It's about understanding the domain and creating software that reflects that understanding. 🎯
