shop-pos/
├── client/ # React Frontend
├── server/ # Node.js Backend
├── database/ # MongoDB Models
└── docs/ # Design Documentation

System Overview
Project Description
A comprehensive Point of Sale (POS) system for retail shops handling purchases, inventory, sales, and profit management.

Core Features
Product Management - CRUD operations for products with inventory tracking

Purchase Orders - Supplier ordering and management

Goods Receipt - Inventory receiving and stock updates

Sales Processing - POS interface with cart management

Profit Management - Margin calculation and pricing rules

Reporting - Sales analytics and inventory reports

Technology Stack
Frontend: React 18, Material-UI, Chart.js, Axios

Backend: Node.js, Express.js, MongoDB, Mongoose

Authentication: JWT Tokens

State Management: React Context API / Redux (optional)

Architecture

shop-pos/
├── client/ # React Frontend Application
│ ├── public/
│ ├── src/
│ │ ├── components/ # Reusable UI components
│ │ ├── pages/ # Route-level components
│ │ ├── services/ # API service layers
│ │ ├── contexts/ # React contexts for state management
│ │ ├── hooks/ # Custom React hooks
│ │ ├── utils/ # Helper functions and utilities
│ │ └── styles/ # Global styles and themes
│ ├── package.json
│ └── README.md
├── server/ # Node.js Backend Application
│ ├── controllers/ # Route handlers
│ ├── models/ # MongoDB schemas
│ ├── routes/ # API route definitions
│ ├── middleware/ # Custom middleware
│ ├── services/ # Business logic layer
│ ├── utils/ # Helper functions
│ ├── config/ # Database and app configuration
│ ├── server.js # Application entry point
│ └── package.json
└── docs/ # Documentation

Scope
The system will manage retail shop operations including sales processing, inventory management, purchase ordering, goods receiving, profit calculation, and reporting.

Definitions
POS: Point of Sale

SKU: Stock Keeping Unit

PO: Purchase Order

GRN: Goods Received Note

COGS: Cost of Goods Sold

GMROI: Gross Margin Return on Investment

System Overview
System Objectives
Streamline sales transactions and checkout process

Maintain accurate inventory levels in real-time

Manage supplier purchases and goods receiving

Calculate and optimize profit margins

Generate comprehensive business reports

Prevent stockouts and overstocking

Key Features
Sales Management - Process customer sales and payments

Inventory Control - Track stock levels and movements

Purchase Management - Create and manage supplier orders

Goods Receiving - Process incoming inventory

Profit Management - Set and monitor pricing strategies

Reporting - Generate business intelligence reports

User Roles and Permissions

1. Cashier
   Permissions:

Process sales transactions

View product information and prices

Handle returns and refunds (limited)

Print receipts

View own sales history

Restrictions:

Cannot modify product prices

Cannot access profit settings

Cannot create purchase orders

Cannot view financial reports

2. Store Manager
   Permissions:

All Cashier permissions

Manage products and categories

Set pricing and discounts

View all sales reports

Manage inventory levels

Process purchase orders

Handle goods receiving

Manage customer data

View profit analytics

Restrictions:

Cannot modify system settings

Cannot manage user accounts

3. Administrator
   Permissions:

All Store Manager permissions

Manage user accounts and roles

Configure system settings

Set profit margins and pricing rules

Access all financial reports

Backup and restore data

Modify product categories

Supplier management

Functional Requirements
FR1: Product Management
FR1.1: Product Creation
Description: System shall allow authorized users to add new products to inventory
Inputs: SKU, name, description, category, cost price, selling price, stock quantity, supplier, barcode, unit
Validation:

SKU must be unique

Cost price and selling price must be positive numbers

Stock quantity cannot be negative

Required fields: SKU, name, category, cost price, selling price

FR1.2: Product Update
Description: System shall allow editing of existing product information
Business Rules:

Price changes should maintain audit trail

Stock quantity can only be updated through proper inventory movements

Inactive products cannot be sold

FR1.3: Product Search and Filter
Description: Users shall be able to search products by name, SKU, barcode, or category
Performance: Search results should display within 2 seconds for up to 10,000 products

FR2: Sales Processing
FR2.1: POS Interface
Description: System shall provide an intuitive interface for processing sales
Requirements:

Display product grid with images and prices

Real-time cart updates

FR2.2: Cart Management
Description: System shall manage shopping cart operations
Functions:

Add/remove products from cart

Modify quantities

Apply discounts

Calculate totals including tax

FR2.4: Receipt Generation
Description: System shall generate sales receipts
Content: Store info, sale number, date, items, quantities, prices, totals, payment method, change due

FR3: Inventory Management
FR3.1: Stock Level Tracking
Description: System shall maintain accurate stock quantities
Business Rules:

Automatic deduction on sales

Automatic addition on goods receipt

Real-time stock updates

Prevent sales when insufficient stock

FR3.2: Low Stock Alerts
Description: System shall notify users when stock levels fall below threshold
Triggers: Stock quantity ≤ reorder point
Notification Methods: Dashboard alerts, email notifications

FR3.3: Stock Adjustment
Description: System shall allow manual stock adjustments with reason tracking
Required: Adjustment reason, quantity change, user authorization

FR4: Purchase Management
FR4.1: Purchase Order Creation
Description: System shall allow creation of purchase orders to suppliers
Process:

Select supplier

Add products and quantities

Set unit costs

Calculate totals

Submit for approval (if required)

FR4.2: PO Status Tracking
Description: System shall track purchase order status
Status Values: Draft, Ordered, Partial, Received, Cancelled

FR5: Goods Receiving
FR5.1: Goods Receipt Processing
Description: System shall process incoming goods against purchase orders
Process:

Select purchase order

Enter received quantities

Record batch numbers and expiry dates (if applicable)

Update stock levels automatically

Generate goods received note

FR5.2: Partial Receiving
Description: System shall support partial receipt of purchase orders
Business Rules: PO status should update to "Partial" when not fully received

FR6: Profit Management
FR6.1: Profit Calculation
Description: System shall calculate profit margins automatically
Calculations:

Profit Amount = Selling Price - Cost Price

Profit Margin = (Profit Amount / Cost Price) × 100

Track profit per sale and per product

FR6.2: Pricing Rules
Description: System shall allow setting automated pricing rules
Rule Types:

Percentage markup on cost

Fixed amount markup

Category-based pricing

Volume-based pricing tiers

FR6.3: Margin Monitoring
Description: System shall monitor and report on profit margins
Alerts: Notify when margins fall below target levels

FR7: Reporting and Analytics
FR7.1: Sales Reports
Report Types:

Daily sales summary

Product sales performance

Category sales analysis

Payment method breakdown

Hourly sales trends

FR7.2: Inventory Reports
Report Types:

Stock valuation

Slow-moving items

Out-of-stock items

Inventory turnover

GMROI analysis

FR7.3: Profitability Reports
Report Types:

Gross profit by product

Gross profit by category

Margin trends over time

Most profitable customers

Use Cases
UC1: Process Sale
Actor: Cashier
Preconditions:

User is logged in with Cashier role

POS system is operational

Products are available in inventory

Main Flow:

Cashier scans product barcode or selects from product list

System adds product to cart with current selling price

Cashier repeats step 1 for all products

Cashier enters customer information (optional)

System calculates subtotal, tax, and total

Cashier selects payment method

Customer makes payment

System processes payment and updates inventory

System generates receipt

Sale is recorded in database

Alternative Flows:

Insufficient Stock: System alerts cashier and prevents sale completion

Price Override: Manager authorization required for price changes

Return Item: Process return with receipt verification

Postconditions:

Inventory levels updated

Sale recorded in database

Financial totals updated

UC2: Create Purchase Order
Actor: Store Manager
Preconditions:

User is logged in with Manager role

Low stock alerts are generated

Supplier information is available

Main Flow:

Manager accesses Purchase Order module

System displays low stock alerts

Manager selects supplier

Manager adds products to PO with quantities

System calculates estimated costs

Manager reviews and submits PO

System generates PO document

PO status set to "Ordered"

Postconditions:

PO created and tracked

Supplier notified (if integrated)

UC3: Receive Goods
Actor: Store Manager
Preconditions:

Purchase order exists with "Ordered" status

Goods are delivered from supplier

Main Flow:

Manager accesses Goods Receiving module

System displays pending purchase orders

Manager selects relevant PO

System displays ordered items

Manager enters received quantities for each item

Manager records batch/expiry information

System updates inventory levels

System updates PO status

System generates goods received note

Postconditions:

Inventory levels increased

PO status updated

Stock valuation updated

User Stories
Sales Module
US1: As a cashier, I want to scan product barcodes so that I can quickly add items to the sale

Acceptance Criteria:

Barcode scanner input is recognized

Product details auto-populate in cart

Error message shown for invalid barcodes

US2: As a cashier, I want to process multiple payment methods so that I can accommodate different customer preferences

Acceptance Criteria:

Cash payments calculate change automatically

Card payments integrate with payment terminal

Mixed payments are supported

Inventory Module
US3: As a manager, I want to receive low stock alerts so that I can reorder products before they run out

Acceptance Criteria:

Alerts appear on dashboard when stock ≤ reorder point

Email notifications sent for critical items

Alert thresholds are configurable per product

US4: As a manager, I want to adjust stock quantities with reasons so that I can correct inventory discrepancies

Acceptance Criteria:

Reason codes available (damage, theft, count error)

Audit trail maintained for all adjustments

Manager authorization required for large adjustments

Purchase Module
US5: As a manager, I want to create purchase orders from low stock alerts so that I can efficiently replenish inventory

Acceptance Criteria:

One-click PO creation from alert list

Supplier and pricing information auto-filled

Order quantities based on historical sales data

Profit Management
US6: As an administrator, I want to set category-wide profit margins so that I can maintain consistent pricing

Acceptance Criteria:

Margin rules apply to new products automatically

Existing product prices can be bulk-updated

Override capability for individual products

Non-Functional Requirements
Performance Requirements
Response Time: POS operations < 2 seconds

Search Performance: Product search < 3 seconds for 50,000 products

Concurrent Users: Support 10+ simultaneous cashiers

Data Volume: Handle 10,000+ products and 1,000+ daily transactions

Reliability Requirements
Availability: 99.5% uptime during business hours

Data Integrity: Automatic backups every 4 hours

Recovery: System restore within 2 hours of failure

Security Requirements
Authentication: Secure login with password policies

Authorization: Role-based access control

Audit Trail: Complete transaction logging

Data Protection: Encryption of sensitive data

Usability Requirements
Training Time: Cashiers should be proficient within 1 hour

Accessibility: Support for keyboard navigation and screen readers

Multi-language: Support for English and Spanish initially

Business Rules
Pricing and Discounts
BR1: Maximum discount without manager approval: 10%
BR2: Price overrides require manager PIN authorization
BR3: Seasonal discounts automatically expire on set dates

Inventory Management
BR4: Negative stock quantities are not allowed
BR5: Products with zero stock cannot be sold
BR6: Stock adjustments > 10% require dual authorization

Sales Processing
BR7: All sales must have at least one item
BR8: Returns require original receipt or manager approval
BR9: Voided sales require manager authorization and reason

Financial Controls
BR10: End-of-day reconciliation required
BR11: Cash drawer limits: $500 opening, $1000 maximum
BR12: Daily sales reports automatically generated at closing

Supplier Management
BR13: Preferred suppliers get automatic PO generation
BR14: Supplier performance tracked by delivery time and quality
