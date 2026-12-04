## StorePilot AI

# AI-E-commerce-Store-Operations-Automation-System
An AI-powered e-commerce operations system built with n8n, OpenAI, Supabase, JavaScript, Gmail, and Webhooks. It acts as a digital store manager that understands customer requests, retrieves business data, processes orders, manages inventory, handles support inquiries, and records return requests through automated workflows.

The system combines AI-powered request understanding with structured database operations to reduce manual work and improve store management.

---

## Project Overview

Managing an e-commerce store involves handling customer inquiries, checking orders, monitoring inventory, processing new purchases, and responding to return requests.

This project automates these operations through an AI-powered workflow.

Customers can interact with the system through email or webhook-based requests. The AI agent identifies the intent, retrieves relevant information from Supabase, and generates a structured response. n8n then routes the request to the appropriate workflow for processing.

**The main objective is to create a centralized AI store manager capable of handling multiple e-commerce operations through one automation system.**

## Key Features

- **AI-Powered Store Manager:** Understands customer requests and identifies the appropriate business operation.
- **Automated Order Creation:** Validates order information, checks product availability, calculates totals, and creates order records.
- **Customer Management:** Identifies existing customers and automatically creates customer records when required for a new order.
- **Order Management:** Retrieves order information, including payment, fulfillment, and order status.
- **Inventory Management:** Checks available stock, calculates remaining inventory, and updates quantities after successful order processing.
- **Shipment Management:** Creates shipment records and supports shipment tracking workflows.
- **Customer Support:** Generates contextual responses using retrieved store, customer, order, and product information.
- **Return Request Management:** Validates and records return or refund requests for review.
- **Automated Notifications:** Sends customer responses and store-owner notifications.
- **Multiple Input Channels:** Accepts requests through Gmail and webhooks.

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and business logic |
| OpenAI GPT-5 mini | AI-powered request understanding |
| Supabase | Database and structured data storage |
| JavaScript | Data transformation, validation, and calculations |
| Gmail | Customer email communication |
| Webhooks | External request handling and API communication |
| AfterShip | Shipment tracking integration component |

---

## System Architecture

The system follows a modular architecture in which AI handles request understanding and n8n handles operational execution.

```mermaid
flowchart TD
    A[Customer Request] --> B{Input Channel}
    B --> C[Gmail Trigger]
    B --> D[Webhook Trigger]

    C --> E[Normalize Input]
    D --> E

    E --> F[OpenAI AI Agent]
    F <--> G[Supabase Data Tools]

    G --> H[Stores]
    G --> I[Customers]
    G --> J[Products & Inventory]
    G --> K[Orders]
    G --> L[Shipments]
    G --> M[Operations]

    F --> N[Parse Agent Output]
    N --> O[Intent-Based Routing]

    O --> P[Order Processing]
    O --> Q[Order Details]
    O --> R[Shipment Tracking]
    O --> S[Inventory Management]
    O --> T[Customer Support]
    O --> U[Return Requests]

    P --> V[Supabase Updates]
    U --> V

    P --> W[Customer Response]
    Q --> W
    R --> W
    S --> W
    T --> W
    U --> W

    W --> X{Reply Channel}
    X --> Y[Gmail Response]
    X --> Z[Webhook Response]

    P --> AA[Store Owner Notification]
```

## How It Works

### 1. Request Reception

The workflow accepts incoming requests through two channels:

- **Gmail Trigger:** Captures customer emails, including sender information, subject, message, and thread details.
- **Webhook Trigger:** Receives structured requests from external applications, APIs, or testing tools such as Postman.

Both channels connect to the same input-normalization process.

### 2. Input Normalization

The `Normalize Input` JavaScript node converts incoming requests into a consistent structure.

It extracts:
- Customer message
- Customer name and email when available
- Request payload
- Input source
- Email and message identifiers
- Reply channel information

This allows the AI agent to process requests consistently, regardless of the original input channel.

### 3. AI Request Understanding

The OpenAI-powered AI Agent analyzes the customer's message and identifies the appropriate intent.

It uses connected Supabase tools to retrieve relevant information from:

- `stores`
- `customers`
- `products_inventory`
- `orders`
- `shipments`
- `operations`

The agent is instructed to verify information using available data sources rather than inventing customer records, product details, inventory quantities, order statuses, or store policies.

It returns a structured JSON response containing the detected intent, retrieved information, lookup statuses, and a customer-facing message.

### 4. Intent-Based Routing

After the AI response is parsed, an n8n Switch node routes the request to the appropriate workflow.

The system supports six primary intents:

| Intent | Function |
|---|---|
| `create_new_order` | Validate and process a new order |
| `get_order_details` | Retrieve existing order information |
| `track_shipment` | Retrieve shipment and tracking information |
| `manage_inventory` | Check product availability and inventory levels |
| `handle_customer_support` | Respond to customer inquiries |
| `process_return_request` | Validate and record return requests |

Unknown requests are routed to the customer-support response workflow.

---

## Core Automation Workflows

### 1. Automated Order Processing

The order-processing workflow handles new order requests from validation through database updates.

**Execution sequence:**

1. Receive the structured order information from the AI Agent.
2. Identify and verify the store.
3. Check whether the customer already exists.
4. Generate customer identifiers if a new customer record is required.
5. Verify every requested product against the inventory database.
6. Validate requested quantities and available stock.
7. Retrieve product prices from the database when available.
8. Check for duplicate order references.
9. Calculate subtotal, VAT, shipping cost, and total amount.
10. Generate the required order identifiers.
11. Create the customer record when necessary.
12. Insert the order into Supabase.
13. Create a shipment record.
14. Split order items for individual inventory updates.
15. Update inventory quantities.
16. Generate the final order response.
17. Send a customer confirmation and notify the store owner.

**Order validation includes:**
- Store verification
- Customer verification
- Product matching
- SKU validation
- Quantity validation
- Stock availability checks
- Duplicate order checks
- Price verification
- Financial calculations

Invalid orders are routed to a rejection response instead of proceeding through the successful order-creation path.

### 2. Customer Management

The system checks customer records before processing a new order.

For existing customers, it reuses the verified customer identifier.

For new customers, it generates:
- Customer UUID
- External customer reference
- Customer name
- Email address
- Phone number
- Creation and update timestamps

The customer record is stored in Supabase and linked to the corresponding store.

### 3. Order Management

The system retrieves existing order information from Supabase.

It can provide:
- Order ID
- External order ID
- Order number
- Customer and store references
- Payment status
- Fulfillment status
- Order status
- Ordered products
- Subtotal
- Shipping cost
- Tax
- Total amount
- Currency
- Shipping address
- Order date

This allows customers to request order information without manually searching database records.

### 4. Inventory Management

Inventory information is retrieved from the `products_inventory` table.

The system calculates available inventory using:

```javascript
available_stock = quantity_on_hand - quantity_reserved;
```

It evaluates inventory using:
- Quantity on hand
- Quantity reserved
- Available stock
- Reorder point
- Safety stock
- Requested quantity

After a valid order is processed, the inventory workflow updates the relevant product quantities using the product SKU and store ID.

The inventory report can identify:
- In-stock products
- Low-stock products
- Out-of-stock products

### 5. Shipment Management & Tracking

The system maintains shipment records linked to orders.

Shipment information can include:
- Shipment ID
- Order ID
- Carrier
- Tracking number
- Shipment status
- Estimated delivery
- Tracking events

The tracking workflow checks whether a tracking number is available and routes the request accordingly.

An AfterShip integration component is included for retrieving external tracking updates. Its activation and configuration are required before live tracking can be relied upon.

### 6. Customer Support Automation

The AI agent handles general customer inquiries by retrieving relevant information from available database tools and knowledge sources.

It can assist with:
- Product availability questions
- Order-related questions
- Shipping inquiries
- Inventory questions
- Store-related questions
- Return policy inquiries

Responses are generated using retrieved information and are designed to avoid unsupported claims.

### 7. Return Request Management

The return workflow checks the relevant customer, store, and order information before recording a return request.

When the required information is available, it creates an operation record in the Supabase `operations` table.

The record can include:
- Operation ID
- Store ID
- Customer ID
- Order ID
- Operation type
- Priority
- Description
- Status

Return requests are recorded with a `pending_review` status.

**Important:** This workflow records return and refund requests. It does not automatically approve returns or issue refunds.

---

## Supabase Database Structure

The system uses six principal tables to organize e-commerce data.

| Table | Responsibility |
|---|---|
| `stores` | Store information, platform, currency, timezone, and settings |
| `customers` | Customer profiles and store associations |
| `products_inventory` | Product catalog, pricing, SKUs, and inventory quantities |
| `orders` | Order records, line items, payment, fulfillment, and financial details |
| `shipments` | Shipment records, carrier information, and tracking data |
| `operations` | Return requests and other operational records |

### Database Relationships

```mermaid
erDiagram
    STORES ||--o{ CUSTOMERS : has
    STORES ||--o{ PRODUCTS_INVENTORY : contains
    STORES ||--o{ ORDERS : receives
    STORES ||--o{ OPERATIONS : manages

    CUSTOMERS ||--o{ ORDERS : places
    ORDERS ||--o{ SHIPMENTS : has

    CUSTOMERS ||--o{ OPERATIONS : submits
    ORDERS ||--o{ OPERATIONS : references
    PRODUCTS_INVENTORY ||--o{ OPERATIONS : references
```

These represent the logical relationships used by the workflow; actual foreign-key constraints depend on the Supabase database configuration.

---

## Data Validation & Reliability

The system uses structured validation and source-of-truth rules to reduce incorrect operations.

Key controls include:

- Verify store information before processing orders.
- Check customer records before creating new customers.
- Match products using SKU or product identifiers.
- Validate stock before accepting an order.
- Prefer database product prices when available.
- Check for duplicate order references.
- Calculate order totals programmatically.
- Reject invalid order requests.
- Keep AI-generated customer messages separate from internal operational data.
- Avoid inventing tracking numbers, delivery estimates, or return decisions.

The AI Agent is responsible for understanding requests and retrieving information. Dedicated n8n workflow nodes handle database inserts, inventory updates, and other operational actions.

---

## Example Use Cases

**New Order**

A customer submits an order containing multiple products. The system checks the customer, validates each product and quantity, calculates the order total, creates the required records, and updates inventory.

**Order Inquiry**

A customer provides an order number. The system retrieves the matching order and returns its payment and fulfillment information.

**Inventory Inquiry**

A customer asks whether a product is available. The system checks current inventory and calculates available stock.

**Shipment Inquiry**

A customer requests an order update. The system retrieves the associated shipment information and follows the configured tracking workflow.

**Return Request**

A customer requests a return. The system checks relevant records and logs the request for review.

---

## Project Architecture Principles

This project is designed around a few important principles:

1. **AI for understanding:** Use an AI agent to interpret natural-language requests and identify business intent.
2. **Database as the source of truth:** Retrieve actual business information rather than relying on assumptions.
3. **Automation for execution:** Use n8n nodes and JavaScript for validation, calculations, routing, and database operations.
4. **Modular workflows:** Keep order processing, inventory, shipment tracking, and customer support logically separated.
5. **Structured communication:** Maintain a consistent JSON response format for downstream processing.
6. **Controlled operations:** Validate information before executing database changes and keep return approval separate from request logging.

## Repository Contents

```text
AI-Ecommerce-Store-Operations/
│
├── README.md
├── workflow/
│   └── ecommerce-store-operations.json
│
└── docs/
    ├── system-architecture.md
    └── database-schema.md
```

*The directory structure above is a suggested repository organization. Add the corresponding files if you choose to publish them.*

## Setup & Configuration

To run the workflow in your own environment:

1. Install or access an n8n instance.
2. Create a Supabase project.
3. Configure the six database tables described above.
4. Add the required Supabase credentials in n8n.
5. Configure OpenAI credentials and the chat model.
6. Import the n8n workflow JSON.
7. Configure the Gmail trigger and webhook endpoint.
8. Configure the required email and webhook response nodes.
9. Configure AfterShip credentials and enable its tracking node if live tracking is required.
10. Test each supported intent with sample requests before using the workflow with real store data.

**Security:** Never publish API keys, access tokens, database passwords, webhook secrets, or credential exports in a public repository. Use n8n credentials and environment-specific configuration.

## Current Implementation Notes

- The uploaded workflow uses Supabase as its structured data store.
- The AI Agent is configured for read-only retrieval; downstream n8n nodes perform operational writes.
- The uploaded export includes an AfterShip tracking node that is disabled and requires configuration before live use.
- The workflow instructions refer to Knowledge Base searches. Ensure the relevant Knowledge Base source or integration is configured in the deployment.
- The uploaded workflow export is marked inactive. Activate the configured workflow in n8n when it is ready for deployment.

## Future Improvements

Potential extensions include:

- Native Shopify API integration for live store synchronization.
- Automated payment verification and payment-provider integration.
- More robust shipment and carrier synchronization.
- Return eligibility automation and approval workflows.
- Low-stock alerts and supplier purchase-order automation.
- Transaction-safe order and inventory updates.
- Store-level access controls and optimized database filtering.
- Execution monitoring, retry handling, and error notifications.
- Analytics dashboards for orders, customers, and inventory.

---

## Project Summary

This project demonstrates how AI agents and workflow automation can work together to manage practical e-commerce operations.

By combining natural-language understanding, structured database retrieval, JavaScript-based validation, and automated business workflows, the system provides a centralized approach to handling customer requests and store operations.

**Built with n8n, OpenAI, Supabase, JavaScript, Gmail, and Webhooks.**

## Screeenshots

##  Create Order
![CREATE-ORDER.jpeg](CREATE-ORDER.jpeg),

## Order Rejected
![ORDER-REJECTED.jpeg](ORDER-REJECTED.jpeg),

## Manage Inventory
![MANAGE-INVENTORY.jpeg](MANAGE-INVENTORY.jpeg),

## Return Handle 
![RETURN-HANDLE.jpeg](RETURN-HANDLE.jpeg),

## Shipment Check
![SHIPMENT-CHECK.jpeg](SHIPMENT-CHECK.jpeg),

## New Order Received Email
![ORDER-RECIEVED.jpeg](ORDER-RECIEVED.jpeg),

## Inventory Report Email
![INVENTORY-MANAGE-EMAIL.jpeg](INVENTORY-MANAGE-EMAIL.jpeg),













