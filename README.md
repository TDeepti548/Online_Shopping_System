# Ecommerce Store MERN Project

This project is a MERN ecommerce system with three main parts:

- `frontend` - customer shopping website
- `admin` - admin dashboard
- `backend` - API server for products, users, cart, orders, uploads, and payments

## Project Workflow

### Customer Workflow

1. Customer visits the store frontend.
2. Products are loaded from the backend.
3. Customer browses collections, searches products, filters items, and opens product details.
4. Customer registers or logs in.
5. Customer adds products to cart by selecting size and quantity.
6. Customer reviews cart and proceeds to checkout.
7. Customer enters delivery details.
8. Customer places an order using Cash on Delivery or Stripe.
9. Customer can view order history from the orders page.

### Admin Workflow

1. Admin logs in from the admin panel.
2. Admin can add new products with images, category, subcategory, price, sizes, and bestseller status.
3. Admin can view the product list.
4. Admin can remove products.
5. Admin can view all customer orders.
6. Admin can update order status.

### Backend Workflow

1. Backend receives requests from the frontend and admin apps.
2. User routes handle customer registration, customer login, and admin login.
3. Product routes handle product listing, product creation, product removal, and single product lookup.
4. Cart routes handle adding items, updating quantities, and loading saved cart data.
5. Order routes handle order placement, payment verification, user orders, all orders, and order status updates.
6. Product images are uploaded through the backend and stored using the image upload service.
7. Payment requests are handled through the order routes.

## Project Sections

### Frontend

Customer-facing ecommerce app.

Main sections:

- Home
- Collection
- Product Details
- Cart
- Login/Register
- Checkout
- Orders
- About
- Contact

### Admin

Admin dashboard for store management.

Main sections:

- Login
- Add Product
- Product List
- Orders

### Backend

API layer used by both frontend and admin.

Main sections:

- User APIs
- Product APIs
- Cart APIs
- Order APIs
- Authentication middleware
- Admin authentication middleware
- File upload middleware

## Frontend Routes

| Route | Section |
| --- | --- |
| `/` | Home |
| `/collection` | Collection |
| `/about` | About |
| `/contact` | Contact |
| `/product/:productId` | Product details |
| `/cart` | Cart |
| `/login` | Login/Register |
| `/place-order` | Checkout |
| `/orders` | User orders |
| `/verify` | Stripe payment verification |

## Admin Routes

| Route | Section |
| --- | --- |
| `/add` | Add product |
| `/list` | Product list |
| `/orders` | Orders |

## API Endpoints

Base API groups:

- `/api/user`
- `/api/product`
- `/api/cart`
- `/api/order`

## User APIs

| Method | Endpoint | Purpose | Auth |
| --- | --- | --- | --- |
| `POST` | `/api/user/register` | Register customer | No |
| `POST` | `/api/user/login` | Login customer | No |
| `POST` | `/api/user/admin` | Login admin | No |

## Product APIs

| Method | Endpoint | Purpose | Auth |
| --- | --- | --- | --- |
| `GET` | `/api/product/list` | Get all products | No |
| `POST` | `/api/product/add` | Add product | Admin |
| `POST` | `/api/product/remove` | Remove product | Admin |
| `POST` | `/api/product/single` | Get single product | Admin |

## Cart APIs

| Method | Endpoint | Purpose | Auth |
| --- | --- | --- | --- |
| `POST` | `/api/cart/get` | Get user cart | User |
| `POST` | `/api/cart/add` | Add item to cart | User |
| `POST` | `/api/cart/update` | Update cart quantity | User |

## Order APIs

| Method | Endpoint | Purpose | Auth |
| --- | --- | --- | --- |
| `POST` | `/api/order/place` | Place Cash on Delivery order | User |
| `POST` | `/api/order/stripe` | Create Stripe order checkout | User |
| `POST` | `/api/order/verifyStripe` | Verify Stripe payment | User |
| `POST` | `/api/order/razorpay` | Razorpay order route | User |
| `POST` | `/api/order/userorders` | Get logged-in user's orders | User |
| `POST` | `/api/order/list` | Get all orders | Admin |
| `POST` | `/api/order/status` | Update order status | Admin |

## API Flow Summary

### Registration/Login

```text
Frontend -> /api/user/register or /api/user/login -> Backend returns token -> Frontend stores token
```

### Product Listing

```text
Frontend -> /api/product/list -> Backend returns products -> Products shown in frontend
```

### Add Product

```text
Admin -> /api/product/add -> Backend uploads images -> Product saved -> Product appears in store
```

### Cart

```text
Frontend -> /api/cart/add or /api/cart/update -> Backend updates user cart -> Cart page shows latest data
```

### Cash on Delivery Order

```text
Frontend -> /api/order/place -> Backend creates order -> Cart is cleared -> User sees order history
```

### Stripe Order

```text
Frontend -> /api/order/stripe -> Backend creates checkout session -> Stripe payment -> /api/order/verifyStripe
```

### Admin Order Management

```text
Admin -> /api/order/list -> Admin views all orders -> /api/order/status updates order status
```

## Payment Status

- Cash on Delivery flow is available.
- Stripe checkout flow is available.
- Razorpay route exists, but the implementation is not completed.

## Notes

- User-protected APIs require a user token.
- Admin-protected APIs require an admin token.
- The same backend is used by both the customer frontend and the admin dashboard.
