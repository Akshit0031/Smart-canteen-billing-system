# Smart-canteen-billing-system


**A smart, web-based canteen management solution for faster billing, automated inventory management, and intelligent sales analytics.**


## 📌 About the Project

The **Smart Canteen Billing System** is a web-based application designed to modernize traditional college and campus canteen operations.

Traditional canteens often face problems such as slow manual billing, incorrect calculations, inventory mismanagement, and a lack of real-time sales information.

This project provides an integrated solution through digital Point of Sale (POS) billing, QR/barcode scanning, automatic inventory updates, digital receipts, sales analytics, and AI-powered recommendations.

The system connects every operation, from selecting a food item to generating a receipt and updating inventory.

## ✨ Key Features

### 1. Digital POS & Smart Cart
- Fast product selection and search.
- Category-based product browsing.
- Quantity management.
- Automatic subtotal, GST, and discount calculation.
- Multiple payment options: Cash, UPI, and Card.

### 2. QR & Barcode Scanning
- Scan products using a browser camera.
- QR and barcode-based product identification.
- Manual barcode entry as a fallback.

### 3. Inventory Management
- Automatic stock deduction after successful checkout.
- Real-time stock tracking.
- Low-stock alerts.
- Product restocking functionality.
- Inventory transaction history.

### 4. Digital Receipts
- Automatic receipt generation.
- Unique order identification.
- Printable thermal-style receipts.
- Complete order information.

### 5. Sales Analytics Dashboard
- Total revenue tracking.
- Daily order statistics.
- Best-selling products.
- Category-wise sales analysis.
- Payment method breakdown.

### 6. Admin & Cashier Management
- Role-based authentication.
- Separate Admin and Cashier permissions.
- Protected administrative operations.

### 7. Gemini AI Advisor
- AI-powered sales insights.
- Inventory-based restocking suggestions.
- Product demand recommendations.
- Sales trend analysis.

The AI advisor provides read-only recommendations and does not directly modify billing, stock, or payment records.

## 🛠️ Technology Stack

| Component | Technologies |
|---|---|
| Frontend | React 19, TypeScript |
| Build Tool | Vite |
| Styling | Tailwind CSS v4 |
| Charts | Chart.js |
| Backend | Node.js, Express.js |
| Database | SQLite |
| Database Mode | WAL, ACID Transactions |
| AI Integration | Google Gemini API |
| QR Scanning | jsQR, BarcodeDetector |
| QR Generation | qrcode |
| Security | scrypt, HMAC-SHA256 |
| Additional Module | C11 |

## 🏗️ System Architecture

The application follows a frontend-backend architecture.

```text
             USER / CASHIER
                   |
                   v
             REACT FRONTEND
                   |
                   v
             EXPRESS API
                   |
          +--------+--------+
          |        |        |
          v        v        v
       BILLING   AUTH   ANALYTICS
          |        |        |
          +--------+--------+
                   |
                   v
              SQLITE DB
                   |
          +--------+--------+
          |                 |
          v                 v
     INVENTORY          GEMINI AI
                            |
                            v
                     SMART INSIGHTS
```

## 🔄 How It Works

1. The cashier selects a product or scans its QR/barcode.
2. The product is added to the smart cart.
3. The system validates product availability and quantity.
4. The backend recalculates prices, GST, discounts, and totals.
5. Checkout is processed through an atomic database transaction.
6. A unique order ID and digital receipt are generated.
7. Inventory is automatically updated.
8. Sales analytics are refreshed.
9. Gemini AI provides insights based on available canteen data.

## 🔐 Security & Reliability

The project incorporates several security and reliability measures:

- Password hashing using scrypt.
- Random salts for password security.
- HMAC-SHA256 bearer-token authentication.
- Role-based route protection.
- Parameterized SQL queries.
- Server-side price validation.
- Stock availability validation.
- Atomic SQLite transactions.
- Database rollback when checkout fails.

**Important:** UPI and Card payments are configured for Demo Mode. The application does not claim to process real payments.

## 🗄️ Database Structure

The application uses SQLite with the following main tables:

| Table | Purpose |
|---|---|
| users | Admin and cashier accounts |
| products | Product details, prices and stock |
| orders | Order and payment information |
| order_items | Products included in each order |
| inventory_transactions | Stock movement history |
| settings | Canteen configuration |

## 🚀 Getting Started

### Prerequisites

- Node.js
- npm
- Git
- A code editor such as Visual Studio Code

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
```

**2. Navigate to the project directory**

```bash
cd YOUR-REPOSITORY
```

**3. Install dependencies**

```bash
npm install
```

**4. Configure environment variables**

Create a `.env` file using the variable names and configuration specified by your project.

Add your Gemini API key if AI functionality is enabled. Keep API keys and other secrets private.

**5. Start the application**

Use the development and server commands defined in the project's `package.json` files.

Refer to the project scripts for the exact startup commands.

## 🧪 Testing

The project includes automated tests for important application functionality, including:

- Billing calculations.
- Inventory updates.
- Stock validation.
- Order creation.
- Dashboard analytics.

Run the test command defined in the project's `package.json`.

## 🎯 Project Objectives

- Reduce manual billing time.
- Improve billing accuracy.
- Automate inventory management.
- Reduce unexpected stock shortages.
- Provide real-time sales information.
- Use AI to support better inventory decisions.

## 🌟 Future Scope

- Integration with real payment gateways.
- Customer-facing ordering interface.
- Mobile application support.
- Advanced demand forecasting.
- Cloud-based deployment and database synchronization.
- Customer feedback and loyalty management.

## 🏆 Hackathon Project

**Project Name:** Smart Canteen Billing System

**Project Category:** Web Application / Smart Management System

**Purpose:** Digital transformation of traditional campus canteen operations.

**Live Application:** https://smartcante.ai.studio/

---

## 👨‍💻 Contributors

Developed as a college hackathon project.

**Developer:** YOUR NAME

**Institution:** YOUR COLLEGE

## 📄 License

This project is developed for educational and hackathon purposes. Add an appropriate open-source license if you intend to distribute the source code publicly.
