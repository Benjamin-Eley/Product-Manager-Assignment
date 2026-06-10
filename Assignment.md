# Product-Manager-Assignment
Job assignment for product manager position at 永吉股份

# Part 1: Product Design

## 1. User Roles and Core Scenarios

| Role | Core Scenarios |
|------|----------------|
| **Customer / Buyer** | Register and log in, browse and search products, view product details, add to cart or Buy Now, submit orders, pay, track orders, view order history, request cancel or refund |
| **Operations Staff** | Create and edit products, manage inventory and restock, review and confirm orders, arrange shipment, handle returns and refunds, view sales reports |
| **Platform Admin** | Manage staff accounts and permissions, configure settings, monitor platform data, handle abnormal orders |

---

## 2. MVP Feature List and Priority

| Module | Feature | Priority | Reason |
|--------|---------|----------|--------|
| Customer Side | Login / Registration | **P0** | Orders and payments must be tied to a user |
| Customer Side | Product List | **P0** | Customers needs to find products |
| Customer Side | Product Detail Page | **P0** | Customers needs to see product info before buying |
| Customer Side | Product Search / Category Filter | **P1** | Small catalogue can be browsed at start |
| Customer Side | Shopping Cart | **P0** | Part of the core flow |
| Customer Side | Submit Order | **P0** | Turns the cart into an order |
| Customer Side | Payment | **P0** | No transaction without it |
| Customer Side | Order List / Order Detail | **P0** | Customers track orders after paying |
| Customer Side | Cancel Order / Refund | **P1** | Can be manual at first |
| Admin Side | Product Management | **P0** | Products must exist before they can be sold |
| Admin Side | SKU / Inventory Management | **P0** | Stock must be tracked to prevent overselling |
| Admin Side | Order Management | **P0** | Staff must process orders before shipping |
| Admin Side | Shipment Management | **P0** | Shipping is part of the core flow |
| Admin Side | User Management | **P2** | Staff accounts can be set up manually at first |
| Admin Side | Data Dashboard | **P2** | Order data can be read manually |

---

## 3. Core Process Design

### Process 1: Customer Order and Payment Process

**Normal flow**

1. Customer adds items to cart or uses Buy Now.
2. Customer goes to checkout and reviews the order.
3. Customer submits. System checks items are on sale and in stock, then totals the order.
4. System creates the order as Pending Payment and reserves stock.
5. Customer goes to payment.
6. Customer pays through the gateway.
7. On success, the order becomes Paid.
8. Order waits for staff to ship it.

**Exception scenarios**

| Exception | Handling | Resulting status |
|-----------|----------|------------------|
| Insufficient inventory | Block the order, available stock is shown | No order created |
| Product off sale but still in cart | Remove it at checkout, notify the customer, continue with the rest | Item removed, order still created for the rest |
| Payment failure | Keep as Pending Payment so customer can retry | Pending Payment |
| Payment timeout | Auto-cancel when the window expires, stock is re released | Cancelled |

**Status changes**

| From | Event | To |
|------|-------|-----|
| Pending Payment | Payment success | Paid |
| Pending Payment | Payment failure | Pending Payment (can be retried) |
| Pending Payment | Payment timeout | Cancelled |

### Process 4: Order Cancellation Process

**Normal flow**

1. Cancellation is triggered.
2. System checks the order status.
3. Pending Payment: set to Cancelled, release stock. No refund needed.
4. Paid but not shipped: set to Refunding, refund through the gateway, then Cancelled with stock released.
5. Already Shipped: block it; use the return process.

**Exception scenarios**

| Exception | Handling | Resulting status |
|-----------|----------|------------------|
| Order already shipped | Block; use return or refund instead | Unchanged (Shipped) |
| Refund fails at the gateway | Set to Refund Failed for staff to handle manually | Refund Failed |
| Duplicate cancel request | If already Cancelled, ignore it | Cancelled (unchanged) |
| Cancel and ship at the same time | Only one wins, if shipped first, reject the cancel | Whichever is first |

**Status changes**

| From | Event | To |
|------|-------|-----|
| Pending Payment | Customer cancels or timeout | Cancelled |
| Paid (not shipped) | Customer cancels | Refunding |
| Refunding | Refund success | Cancelled |
| Refunding | Refund failure | Refund Failed |
| Shipped | Cancel attempt | Rejected (no change) |

---

## 4.  Simplified PRD - Submit Order Page

**Feature background**

The Submit Order page is the last step before payment. The customer confirms the items, enters an address, sees the total, and commits. Cart becomes an order, and the the system does its final check of price, stock, and availability.

**User goal**

As a customer, I want to review my items, address, and total on one page and confirm, so I can pay knowing everything is correct.

**Page fields**

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| Recipient name | Input | Yes | Who receives the delivery |
| Recipient phone | Input | Yes | Contact for delivery |
| Shipping address | Input / select | Yes | Delivery destination |
| Order items | Display | - | Product name, unit price, quantity, line subtotal |
| Product subtotal | Display | - | Sum of all line subtotals |
| Shipping fee | Display | - | Delivery cost |
| Order total (payable) | Display | - | Subtotal plus shipping |
| Payment method | Select | Yes | Chosen here or on the next page |
| Order note | Input | No | Optional message to the seller |
| Submit Order | Button | - | Creates the order and goes to payment |

**Business rules**

1. On load, re-fetch current price, stock, and on-sale status. Cart data may be old.
2. The server calculates and confirms the total. The shown total is for reference only.
3. Submission needs a valid address and at least one valid item.
4. On submit, re-check stock and on-sale status, then create the order as Pending Payment and reserve stock.
5. Out-of-stock or off-sale items block submission until removed or adjusted.
6. Submitting twice creates only one order.
7. After submit, remove the items from the cart and go to payment.

**Error messages / exception handling**

| Scenario | Message to customer | System behaviour |
|----------|--------------------|------------------|
| Insufficient stock | "Sorry, only {X} of {product} remaining. Please adjust the quantity." | Block submission; highlight the item |
| Product taken off sale | "{product} is no longer available and has been removed from your order." | Remove the item, recalculate the total |
| No shipping address | "Please add a shipping address before submitting." | Block submission |
| Price changed since cart | "The price of {product} has changed. Please review the new total before paying." | Refresh the total; ask the customer to confirm |
| Submission fails | "Order submission failed. Please try again." | No order created; safe to retry |

**Acceptance criteria**

- Given valid items and a valid address, when the customer submits, an order is created as Pending Payment and goes to payment.
- Given an item is out of stock at submission, when the customer submits, no order is created and a stock error is shown.
- Given an item has gone off sale, when the page loads or submission is attempted, the item is removed, the customer is notified, and the total updates.
- Given no address, when the customer submits, submission is blocked with a prompt.
- Given a double-click, when the requests arrive, only one order is created.
- Given a successful submission, the ordered items are removed from the cart.
- The shown total always equals the sum of (unit price x quantity) plus shipping.

---

# Part 2: Technical Understanding

## 5. API Understanding Answers

**1. What can be displayed on the product detail page?**

Product name, images, current price, original price (to show a discount), on-sale status, available stock, units sold, and the variant list (White and Black), each with its own price and stock.

product name, sale status, current price, original price, stock, amount sold, images, variant list (black and white) with its own price and stock

**2. How should price: 19900 be displayed?**

As **199.00**. The price is in cents, so divide by 100 and show two decimals with a currency symbol(¥ or $).

**3. If status = OFF_SALE, how should the page handle it?**

The product is still viewable but cannot be bought. The Buy and Add to Cart buttons are hidden or disabled, with an "Off sale" label. The customer cannot start an order for it.

**4. If total stock is 0, how should the purchase button look?**

Disabled and relabelled "Sold Out". 

**5. If the user selects the Black SKU, how do price and stock change?**

The price changes from 199.00 to 209.00 and the stock changes to 15

**6. What fields are missing? (list 3-5)**

| Missing field | Why it's needed |
|---------------|-----------------|
| currency | Currency field removes any doubt about the unit |
| description | A detail page needs full description text to help the customer decide |
| skuImage | Each variant should have its own image |

---

## 6. Code Logic Reading Answers

**1. What is this function mainly used to determine?**

Whether a customer can place an order for an item. It checks three things (the product is on sale, there is stock, and the quantity does not exceed stock), then returns either permission to submit or the reason it is blocked.

**2. Under what conditions can the user not submit the order?**

- Product not on sale: "Product is off sale"
- Stock is zero or below: "Insufficient inventory"
- Quantity exceeds stock: "Purchase quantity exceeds available inventory"

**3. If productStatus = 'ON_SALE', skuStock = 3, and buyCount = 5, what result
should this function return?**

canSubmit: false, reason: "Purchase quantity exceeds available inventory"

**4. What additional checks do you think should be added to this logic? For example,
purchase limit, login status, address validation, etc.**

| Check | Why |
|-------|-----|
| Login status | Orders must be tied to a logged-in user |
| Shipping address | An order cannot ship without an address |
| Minimum quantity | buyCount should be a positive whole number |
| Payment method | A valid method should be set before the order proceeds |

---

## 7. Order Status Understanding Answers

**1. What should be the initial status after a customer submits an order?**
PENDING_PAYMENT

**2. What should the status become after payment is successful?**
PAID

**3. What should the status become after the merchant ships the order?**
SHIPPED

**4. What should the status become if the customer does not pay within the payment time limit?**
CANCELLED

**5. Please draw or describe the order status transition flow.**
PAID and SHIPPED

**6. Order status transition flow**

An order starts at Pending Payment, then is either paid or cancelled. Once Paid, it is either shipped or refunded. Once Shipped, the customer confirms receipt (Completed) or requests a return (Refunding).

---

## 8. Bug / Exception Analysis Answers

**Possible causes**

| Cause | What's happening |
|-------|------------------|
| Cached page data | The page stock is cached and was not refreshed. It showed 1, but real stock had dropped to 0 |
| Another customer bought it first | Someone ordered the last unit between viewing and submitting. |
| SKU vs total stock mismatch | The total showed 1, but the selected SKU was already 0 |
| Item went invalid in the cart | The product was taken off sale or its SKU changed after being added |
| Stock reserved but not released | Another unpaid order had reserved the unit |

**How I would investigate**

1. Check timing, compare when the page loaded against when the order was submitted.
2. Check the real stock in the database at submission time, for both the total and the SKU, confirm which was 0.
3. Check whether the page uses a cache and how often it refreshes.
4. Check order logs for other orders on the same SKU around that time.
5. Confirm the selected SKU matches the stock figure the page showed.
6. Check the product's on-sale status and SKU validity at submission.

---

# Part 3: Data and Metrics

## 9. Core Metrics Design

| Metric | Meaning | Why It Matters |
|--------|---------|----------------|
| **Average Order Value (AOV)** | Total paid value / number of paid orders | Shows spend per order and whether growth comes from more buyers or bigger orders |
| **Cart Abandonment Rate** | Carts not turned into orders / all carts with items | Shows checkout drop-off, a high rate flags checkout friction |
| **Order Cancellation / Payment Timeout Rate** | Cancelled or timed-out orders / submitted orders | Orders submitted but not paid, ties up stock and flags payment friction |
| **Refund Rate** | Refunded orders / paid orders | Post-sale health; a rising rate points to product or fulfilment problems |
| **Repeat Purchase Rate** | Customers with 2 or more orders / all customers | Shows retention, keeping a customer is cheaper than finding a new one |
| **Average Fulfilment Time** | Average time from Paid to Shipped | Shows how fast staff ship, slow shipping hurts satisfaction |
