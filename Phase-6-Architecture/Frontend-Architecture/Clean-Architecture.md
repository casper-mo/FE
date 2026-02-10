# Clean Architecture Principles Applied to Frontend

## Overview

Clean Architecture separates concerns into concentric layers where **inner layers know nothing about outer layers**. Dependencies always point inward. This makes the core business logic independent of frameworks, UI, and databases.

> [!info] The Dependency Rule
> Source code dependencies must only point **inward**. Inner layers define interfaces; outer layers implement them. The domain layer never imports from React, Next.js, or any framework.

---

## The Layers

```
┌──────────────────────────────────────────┐
│           Presentation (React/UI)         │  ← Outermost
│  ┌────────────────────────────────────┐  │
│  │     Infrastructure (APIs, DB)       │  │
│  │  ┌──────────────────────────────┐  │  │
│  │  │   Application (Use Cases)     │  │  │
│  │  │  ┌────────────────────────┐  │  │  │
│  │  │  │   Domain (Entities)     │  │  │  │  ← Innermost
│  │  │  └────────────────────────┘  │  │  │
│  │  └──────────────────────────────┘  │  │
│  └────────────────────────────────────┘  │
└──────────────────────────────────────────┘
```

| Layer | Responsibility | Examples |
|---|---|---|
| **Domain** | Business entities, value objects, business rules | `User`, `Order`, `calculateDiscount()` |
| **Application** | Use cases, orchestrates domain logic | `CreateOrderUseCase`, `LoginUseCase` |
| **Infrastructure** | External services, API calls, persistence | `HttpUserRepository`, `StripePaymentGateway` |
| **Presentation** | UI components, hooks, state management | React components, custom hooks |

---

## Folder Structure

```
src/
├── domain/
│   ├── entities/
│   │   ├── User.ts
│   │   ├── Order.ts
│   │   └── Product.ts
│   ├── value-objects/
│   │   ├── Email.ts
│   │   ├── Money.ts
│   │   └── OrderStatus.ts
│   ├── repositories/
│   │   ├── IUserRepository.ts        ← interface only
│   │   ├── IOrderRepository.ts
│   │   └── IProductRepository.ts
│   └── services/
│       └── IPaymentGateway.ts        ← interface only
│
├── application/
│   ├── use-cases/
│   │   ├── CreateOrderUseCase.ts
│   │   ├── GetUserProfileUseCase.ts
│   │   └── ProcessPaymentUseCase.ts
│   └── dto/
│       ├── CreateOrderDTO.ts
│       └── UserProfileDTO.ts
│
├── infrastructure/
│   ├── repositories/
│   │   ├── HttpUserRepository.ts     ← implements IUserRepository
│   │   ├── HttpOrderRepository.ts
│   │   └── HttpProductRepository.ts
│   ├── services/
│   │   └── StripePaymentGateway.ts   ← implements IPaymentGateway
│   └── api/
│       └── apiClient.ts
│
└── presentation/
    ├── components/
    ├── hooks/
    └── pages/
```

---

## Domain Layer

The domain layer contains **pure business logic** with zero framework dependencies.

### Entity

```typescript
// domain/entities/Order.ts
import { OrderStatus } from '../value-objects/OrderStatus';
import { Money } from '../value-objects/Money';

export interface OrderItem {
  productId: string;
  name: string;
  quantity: number;
  unitPrice: Money;
}

export class Order {
  constructor(
    public readonly id: string,
    public readonly userId: string,
    public items: OrderItem[],
    public status: OrderStatus,
    public readonly createdAt: Date
  ) {}

  get totalAmount(): Money {
    return this.items.reduce(
      (sum, item) => sum.add(item.unitPrice.multiply(item.quantity)),
      Money.zero('USD')
    );
  }

  addItem(item: OrderItem): void {
    if (this.status !== OrderStatus.DRAFT) {
      throw new Error('Cannot add items to a non-draft order');
    }
    const existing = this.items.find((i) => i.productId === item.productId);
    if (existing) {
      existing.quantity += item.quantity;
    } else {
      this.items.push(item);
    }
  }

  removeItem(productId: string): void {
    if (this.status !== OrderStatus.DRAFT) {
      throw new Error('Cannot remove items from a non-draft order');
    }
    this.items = this.items.filter((i) => i.productId !== productId);
  }

  submit(): void {
    if (this.items.length === 0) {
      throw new Error('Cannot submit an empty order');
    }
    if (this.status !== OrderStatus.DRAFT) {
      throw new Error('Order has already been submitted');
    }
    this.status = OrderStatus.PENDING;
  }
}
```

### Value Object

```typescript
// domain/value-objects/Money.ts
export class Money {
  constructor(
    public readonly amount: number,
    public readonly currency: string
  ) {
    if (amount < 0) throw new Error('Amount cannot be negative');
  }

  static zero(currency: string): Money {
    return new Money(0, currency);
  }

  add(other: Money): Money {
    this.assertSameCurrency(other);
    return new Money(this.amount + other.amount, this.currency);
  }

  multiply(factor: number): Money {
    return new Money(this.amount * factor, this.currency);
  }

  format(): string {
    return new Intl.NumberFormat('en-US', {
      style: 'currency',
      currency: this.currency,
    }).format(this.amount);
  }

  private assertSameCurrency(other: Money): void {
    if (this.currency !== other.currency) {
      throw new Error(`Currency mismatch: ${this.currency} vs ${other.currency}`);
    }
  }
}
```

### Repository Interface

```typescript
// domain/repositories/IOrderRepository.ts
import { Order } from '../entities/Order';

export interface IOrderRepository {
  findById(id: string): Promise<Order | null>;
  findByUserId(userId: string): Promise<Order[]>;
  save(order: Order): Promise<Order>;
  delete(id: string): Promise<void>;
}
```

> [!tip] Why Interfaces?
> The domain defines **what** it needs (interfaces). The infrastructure decides **how** to provide it (implementations). This means you can swap HTTP for GraphQL, or mock for testing, without touching domain code.

---

## Application Layer (Use Cases)

Use cases orchestrate domain logic. They depend on domain interfaces, not implementations.

```typescript
// application/use-cases/CreateOrderUseCase.ts
import { Order, OrderItem } from '../../domain/entities/Order';
import { OrderStatus } from '../../domain/value-objects/OrderStatus';
import { IOrderRepository } from '../../domain/repositories/IOrderRepository';
import { IPaymentGateway } from '../../domain/services/IPaymentGateway';
import { CreateOrderDTO } from '../dto/CreateOrderDTO';

export class CreateOrderUseCase {
  constructor(
    private readonly orderRepository: IOrderRepository,
    private readonly paymentGateway: IPaymentGateway
  ) {}

  async execute(dto: CreateOrderDTO): Promise<Order> {
    // 1. Create the order entity
    const order = new Order(
      crypto.randomUUID(),
      dto.userId,
      dto.items,
      OrderStatus.DRAFT,
      new Date()
    );

    // 2. Submit the order (domain validation)
    order.submit();

    // 3. Process payment
    const paymentResult = await this.paymentGateway.charge(
      order.totalAmount,
      dto.paymentMethodId
    );

    if (!paymentResult.success) {
      throw new Error(`Payment failed: ${paymentResult.error}`);
    }

    // 4. Persist the order
    const savedOrder = await this.orderRepository.save(order);

    return savedOrder;
  }
}
```

---

## Infrastructure Layer

Concrete implementations of domain interfaces.

```typescript
// infrastructure/repositories/HttpOrderRepository.ts
import { IOrderRepository } from '../../domain/repositories/IOrderRepository';
import { Order } from '../../domain/entities/Order';
import { apiClient } from '../api/apiClient';

export class HttpOrderRepository implements IOrderRepository {
  async findById(id: string): Promise<Order | null> {
    try {
      const response = await apiClient.get(`/orders/${id}`);
      return this.toDomain(response.data);
    } catch {
      return null;
    }
  }

  async findByUserId(userId: string): Promise<Order[]> {
    const response = await apiClient.get(`/users/${userId}/orders`);
    return response.data.map(this.toDomain);
  }

  async save(order: Order): Promise<Order> {
    const response = await apiClient.post('/orders', this.toDTO(order));
    return this.toDomain(response.data);
  }

  async delete(id: string): Promise<void> {
    await apiClient.delete(`/orders/${id}`);
  }

  // Map API response to domain entity
  private toDomain(data: any): Order {
    return new Order(data.id, data.userId, data.items, data.status, new Date(data.createdAt));
  }

  // Map domain entity to API payload
  private toDTO(order: Order) {
    return {
      id: order.id,
      userId: order.userId,
      items: order.items,
      status: order.status,
    };
  }
}
```

---

## Presentation Layer (React)

```typescript
// presentation/hooks/useCreateOrder.ts
import { useMutation, useQueryClient } from '@tanstack/react-query';
import { CreateOrderUseCase } from '../../application/use-cases/CreateOrderUseCase';
import { HttpOrderRepository } from '../../infrastructure/repositories/HttpOrderRepository';
import { StripePaymentGateway } from '../../infrastructure/services/StripePaymentGateway';
import type { CreateOrderDTO } from '../../application/dto/CreateOrderDTO';

// Wire up dependencies
const orderRepository = new HttpOrderRepository();
const paymentGateway = new StripePaymentGateway();
const createOrderUseCase = new CreateOrderUseCase(orderRepository, paymentGateway);

export function useCreateOrder() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (dto: CreateOrderDTO) => createOrderUseCase.execute(dto),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['orders'] });
    },
  });
}
```

```typescript
// presentation/components/CheckoutButton.tsx
'use client';

import { useCreateOrder } from '../hooks/useCreateOrder';

export function CheckoutButton({ userId, items, paymentMethodId }) {
  const { mutate, isPending, error } = useCreateOrder();

  return (
    <>
      <button onClick={() => mutate({ userId, items, paymentMethodId })} disabled={isPending}>
        {isPending ? 'Processing...' : 'Place Order'}
      </button>
      {error && <p className="text-red-500">{error.message}</p>}
    </>
  );
}
```

---

## Benefits

> [!success] Why Clean Architecture?
> 1. **Testability** — Domain and use cases tested without React/HTTP/DB
> 2. **Framework independence** — Swap React for Vue, Axios for Fetch, etc.
> 3. **Maintainability** — Clear separation; each layer has one job
> 4. **Refactorability** — Change infrastructure without touching business logic

---

## When Is It Overkill?

> [!warning] Trade-Offs
> - Small apps (CRUD with no complex business logic) — adds unnecessary abstraction
> - Rapid prototyping — too much boilerplate upfront
> - If your domain is just "fetch from API and display" — you don't need domain entities
> - Start simple; refactor toward clean architecture when complexity grows

---

## Key Takeaways

> [!abstract] Summary
> - Dependencies always point **inward**: Presentation → Infrastructure → Application → Domain
> - Domain layer has **zero** framework imports
> - Use **interfaces** in the domain; **implementations** in infrastructure
> - Use cases orchestrate domain logic — one use case per business operation
> - Presentation layer consumes use cases through hooks
> - Great for complex business logic; overkill for simple CRUD
