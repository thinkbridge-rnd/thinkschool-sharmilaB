Capstone Idea : MealPause

1. Problem and scope

Customers pay for lunches they don't eat, and the kitchen wastes food. In MealPause, a customer pauses a lunch and gets credit, and the kitchen knows how many lunches to cook.

- Users: Customer and Kitchen Owner. They log in with Entra ID.
- Not included: dinner, undo, online payment and more than one kitchen.

2. Architecture

MealPause is a modular monolith: one app with three separate modules. For a small app, this is easier to build and deploy than microservices.

- Layers: Domain (rules), Application (actions) and Infrastructure (database).
- Main rule: modules never use each other's tables. They talk through contracts.

3. Bounded contexts

- Subscriptions: keeps customer plans and paused lunches.
- Billing: adds credit and notifies the customer.
- Kitchen: creates the daily cooking list.

4.Core aggregate: Subscription

Subscription is the main object. Every pause goes through it, and it checks three rules:

1. It is before 9 PM on the previous day.
2. The lunch is not already paused.
3. The customer's plan is active on that day.

5. Async flows

Flow 1: lunch paused → Service Bus message → Billing adds credit → customer notified.

Flow 2: 9 PM → Kitchen gets the lunch count → saves the cooking list → owner sees it.

The pause and its message are saved together (outbox), so no message is lost.

Solution layout

Repo-thinkschool-sharmilaB

```
thinkschool-sharmilaB
├── docs
│   └── design.md
├── src
│   ├── MealPauseApi
│   └── Modules
│       ├── Subscriptions
│       │   ├── MealPause.Subscriptions.Contracts
│       │   ├── MealPause.Subscriptions.Domain
│       │   ├── MealPause.Subscriptions.Application
│       │   └── MealPause.Subscriptions.Infrastructure
│       ├── Billing
│       │   ├── MealPause.Billing.Domain
│       │   ├── MealPause.Billing.Application
│       │   └── MealPause.Billing.Infrastructure
│       └── Kitchen
│           ├── MealPause.Kitchen.Domain
│           ├── MealPause.Kitchen.Application
│           └── MealPause.Kitchen.Infrastructure
├── tests
│   ├── MealPause.UnitTests
│   └── MealPause.IntegrationTests
├── .gitignore
└── MealPause.slnx
```