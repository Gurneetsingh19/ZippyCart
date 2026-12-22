# ZippyCart

**ZippyCart** is a smart self-checkout and store billing web application. Stores can register to generate a unique customer QR link, customers can scan product barcodes into a live shopping session and generate a checkout QR code, and store staff can verify the cart and complete billing at the counter.

---

## Live Links

- **Frontend (Vercel):** https://zippycart-rho.vercel.app

---

## Features

- **Store Onboarding:** Register a store (`/api/register_store`) and generate a store-specific customer QR link (`/customer?store=<company_id>`).
- **Customer Self-Checkout:**
  - Customer signup and login with JWT authentication (`HS256`).
  - Start an active shopping session (`POST /api/session`).
  - Scan product barcodes using the camera (`html5-qrcode`) and add items to the cart (`POST /api/<session_id>/add`).
  - Lock the cart for checkout (`POST /api/<session_id>/checkout`) and display a checkout QR code (`react-qr-code`).
- **Staff Counter & Verification:**
  - Staff signup and login (`/api/staff/signup`, `/api/staff/login`).
  - Fetch pending customer bills by session ID (`GET /api/staff/<session_id>/Bill`).
  - Mark payment as completed and generate a receipt (`POST /api/staff/<session_id>/payment_completed`).

---

## Tech Stack

### Frontend (`UI/`)
- **Framework & Build:** React 19, React DOM, Vite 8 (`@vitejs/plugin-react`)
- **Routing:** React Router (`react-router-dom` v7)
- **Styling & UI:** Tailwind CSS v3, PostCSS, Autoprefixer, `clsx`, `tailwind-merge`
- **Animations & Icons:** Framer Motion, `react-type-animation`, Lucide React
- **QR / Barcode & Docs:** `html5-qrcode`, `react-qr-code`, `docx`
- **Linting:** Oxlint

### Backend (`Backend/`)
- **Framework:** Python, Flask, Flask-Cors
- **Auth & Security:** `PyJWT` (`HS256` JWT tokens), `Werkzeug` password hashing
- **Database:** MongoDB (`pymongo`)
- **Environment & Server:** `python-dotenv`, `gunicorn`

### Hosting
- **Frontend:** Vercel (with SPA rewrites in `UI/vercel.json`)
- **Backend:** Render

---

## Project Structure

```text
Shoping Mart/
├── Backend/
│   ├── app.py              # Flask app, CORS, customer auth, scan, session & checkout routes
│   ├── company_auth.py     # Store registration blueprint (/api/register_store)
│   ├── staff.py            # Staff auth, bill lookup & payment completion blueprint
│   ├── db.py               # MongoDB connection and collections (smartcart DB)
│   ├── test_db.py          # Quick MongoDB product lookup check
│   └── requirements.txt    # Python dependencies
└── UI/
    ├── index.html          # App HTML entry (title: ZippyCart)
    ├── package.json        # Frontend dependencies and npm scripts
    ├── tailwind.config.js  # Tailwind theme & animations
    ├── vite.config.js      # Vite configuration
    ├── vercel.json         # Vercel SPA rewrite configuration
    └── src/
        ├── App.jsx         # Frontend route definitions
        ├── context/        # CartContext & ToastContext
        ├── components/     # Shared UI components (Header, Card, Button, BottomSheet, Toast)
        └── pages/
            ├── company/    # Landing & store registration (Welcome)
            ├── customer/   # CustomerAuth, Dashboard, Scanner, Cart, CheckoutPrepare, CheckoutQR, CheckoutSuccess
            └── staff/      # StaffLogin, StaffDashboard, CounterDashboard, StaffVerify, StaffPayment, StaffComplete
```

---

## Getting Started

### Prerequisites
- **Node.js** (with npm)
- **Python 3.10+**
- **MongoDB** connection string

### 1. Backend Setup

```bash
cd Backend
pip install -r requirements.txt
```

Create a `.env` file inside `Backend/` with:

```env
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret_key
```

Run the Flask development server:

```bash
python app.py
```

For production (e.g., Render):

```bash
gunicorn app:app
```

### 2. Frontend Setup

```bash
cd UI
npm install
npm run dev
```

Other available frontend scripts:

```bash
npm run build    # Build production bundle into UI/dist
npm run preview  # Preview production build locally
npm run lint     # Run oxlint
```

---

## API Endpoints

### Store
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/register_store` | Register a new store and generate a store QR string |

### Customer & Shopping Session
| Method | Endpoint | Auth | Description |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/auth/signup` | None | Register a customer account |
| `POST` | `/api/auth/login` | None | Log in and receive a 24h customer JWT |
| `POST` | `/api/scan` | None | Look up a product by barcode |
| `POST` | `/api/session` | `Bearer <token>` | Create a new `ACTIVE` shopping session |
| `POST` | `/api/<session_id>/add` | `Bearer <token>` | Add a scanned barcode item to the active session |
| `POST` | `/api/<session_id>/checkout` | `Bearer <token>` | Mark session `CHECKOUT_PENDING` and return QR data |

### Staff
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `POST` | `/api/staff/signup` | Register a staff account |
| `POST` | `/api/staff/login` | Log in and receive a staff JWT |
| `GET` | `/api/staff/<session_id>/Bill` | Fetch `CHECKOUT_PENDING` cart details for billing |
| `POST` | `/api/staff/<session_id>/payment_completed` | Mark session `COMPLETED` and return receipt |

---

## Frontend Routes

- `/` — Landing & Store Registration (`Welcome`)
- `/customer` — Customer Dashboard (`Dashboard`)
- `/scan` — Barcode Scanner (`Scanner`)
- `/cart` — Shopping Cart (`Cart`)
- `/checkout/prepare` — Checkout Preparation (`CheckoutPrepare`)
- `/checkout/qr` — Checkout QR Display (`CheckoutQR`)
- `/checkout/success` — Checkout Success (`CheckoutSuccess`)
- `/staff/login` — Staff Login (`StaffLogin`)
- `/staff/dashboard` — Staff Dashboard (`StaffDashboard`)
- `/staff/counter` — Counter Dashboard (`CounterDashboard`)
- `/staff/verify` — Verify Customer Cart (`StaffVerify`)
- `/staff/payment` — Staff Payment Confirmation (`StaffPayment`)
- `/staff/complete` — Completed Receipt (`StaffComplete`)
