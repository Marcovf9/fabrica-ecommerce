# Ritual Espacios — E-Commerce & ERP Platform

[![CI](https://github.com/Marcovf9/fabrica-ecommerce/actions/workflows/ci.yml/badge.svg)](https://github.com/Marcovf9/fabrica-ecommerce/actions/workflows/ci.yml)
![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.5-6DB33F?logo=springboot&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?logo=mysql&logoColor=white)

**Live at [ritualespacios.com](https://ritualespacios.com)**

End-to-end e-commerce and ERP platform built to order for **Ritual Espacios**, a manufacturer of grills,
outdoor furniture and wrought-iron structures in Argentina. It covers the whole sale — catalog, cart,
Mercado Pago checkout, order tracking — plus the admin side the business runs on: inventory by batch and
size, order handling, delivery notes in PDF and a profitability report.

> The store's interface and the code comments are in Spanish, the language of the client and its customers.

## Screenshots

<!-- Captured from production by the "Screenshots" workflow (Actions → Screenshots → Run workflow). -->

| Storefront | Catalog |
|---|---|
| ![Home](docs/screenshots/home.png) | ![Catalog](docs/screenshots/catalogo.png) |

| Product detail (size variants) | Mobile |
|---|---|
| ![Product](docs/screenshots/producto.png) | <img src="docs/screenshots/mobile.png" alt="Mobile" width="300"> |

<sub>Only public pages are captured: the admin panel shows real customer data.</sub>

## Key features

1. **Mercado Pago checkout** — Preference API with redirect and webhook (IPN) processing that confirms
   payments and updates the order in real time. Bank transfer is also supported, confirmed by the admin.
2. **Inventory by batch and size** — stock is tracked per product, size variant and production batch, with
   its unit cost. Sales consume batches FIFO, so the cost of goods sold is exact, and a size that runs out
   is blocked in the storefront.
3. **Order lifecycle** — `PENDING → PAID → SHIPPED / CANCELLED`, each step with its effect on stock and an
   email to the customer and the admin. Customers follow their order on a public tracking page.
4. **Profitability report** — revenue, production cost and net margin by category, with charts.
5. **Cart recovery** — the email and phone are captured as they are typed, so abandoned checkouts become leads.
6. **Catalog management** — products, prices, sizes and photos (Cloudinary) edited from the panel, and PDF
   delivery notes generated per order.
7. **Meta Ads integration** — browser Pixel events plus server-side Conversions API (Purchase deduplicated by
   order code) and an XML product feed synced hourly with Commerce Manager.

### How a sale flows

```
Customer builds a cart → fills in their details → chooses a payment method
  ├── Bank transfer → order PENDING → admin confirms → PAID
  └── Mercado Pago  → checkout redirect → webhook → PAID
                                              ↓
                        Stock consumed from inventory batches (FIFO)
                        Email to customer and admin
                        Purchase event → Meta Conversions API
```

## Architecture

Two independent applications talking over a JWT-secured REST API.

| Layer | Technology |
|---|---|
| Frontend | React 19 · TypeScript · Vite · Tailwind CSS · React Router · Recharts · SweetAlert2 · Lucide |
| Backend | Java 21 · Spring Boot 3.5 · Spring Security + JWT · Spring Data JPA / Hibernate |
| Database | MySQL 8 · Flyway (versioned migrations) |
| Payments | Mercado Pago SDK (Preference API + webhooks) |
| Media | Cloudinary |
| Documents | OpenPDF (delivery notes) |
| Email | JavaMailSender over SMTP |
| SEO & tracking | JSON-LD (Schema.org), Open Graph, Meta Pixel + Conversions API |
| Deploy | Netlify (frontend) · Render (backend) · own domain over HTTPS |

```
fabrica-ecommerce/
├── frontend/src/
│   ├── pages/        Home, Products, ProductDetail, Tracking, HowToBuy, FAQ, Terms, Admin
│   ├── components/
│   ├── services/     api.ts (axios)
│   ├── types/
│   └── utils/        imageUtils, metaPixel
├── backend/src/main/java/com/fabrica/ecommerce/
│   ├── controller/   Products, Orders, Auth, MetaCatalog, Reports…
│   ├── service/      OrderService, ProductService, MetaConversions, Email, Pdf…
│   ├── model/        Product, Order, OrderItem, InventoryBatch…
│   ├── repository/
│   ├── dto/
│   └── security/     JWT filter, SecurityConfig
└── docker-compose.yml   local MySQL
```

## API

**Public**

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/products/catalog` | Active catalog with stock per size |
| `GET` | `/api/products/categories` | Categories |
| `POST` | `/api/orders` | Create an order |
| `POST` | `/api/orders/webhook` | Mercado Pago webhook |
| `GET` | `/api/orders/:code` | Order detail (tracking) |
| `GET` | `/api/meta/catalog.xml` | Product feed for Meta Ads |

**Admin (JWT)**

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/auth/login` | Admin login |
| `POST` | `/api/products` · `/api/products/:id` | Create / edit a product |
| `DELETE` | `/api/products/:id` | Deactivate a product |
| `POST` | `/api/orders/:code/confirm` | Confirm payment |
| `POST` | `/api/orders/:code/ship` | Mark as shipped |
| `GET` | `/api/reports/profitability` | Profitability report |

## Tests and CI

24 backend tests cover the business-critical paths:

- **Mercado Pago webhook** (`MercadoPagoWebhookTest`): only an `approved` payment for a `PENDING` order
  confirms it; rejected payments, duplicate notifications, unknown references, non-payment topics, malformed
  payloads and Mercado Pago API failures are ignored without breaking the IPN response.
- **Per-size stock** (`OrderServiceStockTest`): FIFO consumption of the purchased size's batches only,
  cost-of-goods calculation, `InsufficientStockException` when a size runs out, idempotent confirmation, and
  stock returned to its original batches when an order is deleted.
- **Batch repository** (`InventoryBatchRepositoryTest`): the per-size availability query on a real database.
- **Security** (`JwtServiceTest`, `DatabaseSeederTest`): token issuing and validation, and the initial admin.

Tests run on an in-memory H2 database (`test` profile), so they need no MySQL or credentials. GitHub Actions
runs them, plus the frontend typecheck and build, on every push to `develop` or `main` and on every pull request.

## Running it locally

Requirements: Java 21, Node 20+ and Docker.

```bash
# 1) MySQL on localhost:3306 (Flyway creates the schema when the backend starts)
docker compose up -d

# 2) Backend on http://localhost:8080
cd backend && ./mvnw spring-boot:run

# 3) Frontend on http://localhost:5173 (points to localhost:8080 by default)
cd frontend && npm install && npm run dev
```

The backend reads its secrets from `backend/src/main/resources/application-secret.properties` (not committed):

```properties
SMTP_PASSWORD=your_gmail_app_password
CLOUDINARY_URL=cloudinary://api_key:api_secret@cloud_name
mercadopago.access.token=your_mp_token
META_CAPI_TOKEN=your_meta_capi_token
```

```bash
cd backend && ./mvnw test
```

## Deployment

| Where | What | Variables |
|---|---|---|
| Render | Spring Boot API and webhook | `SMTP_PASSWORD`, `CLOUDINARY_URL`, `mercadopago.access.token`, `META_CAPI_TOKEN` |
| Netlify | React storefront and admin panel | `VITE_API_URL` |

Branch flow: feature branches → `develop` → `main`, through pull requests.

---

Built by **Marco Vergara Faraon** as a real project for Ritual Espacios.
[LinkedIn](https://www.linkedin.com/in/marco-vergara-faraon-123bb2172) · [GitHub](https://github.com/Marcovf9)
