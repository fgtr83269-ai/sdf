# DID - Bilingual Business Platform

A responsive, accessible bilingual (Arabic ↔ English) website with secure login and a multi-step checkout/payment popup that collects business verification documents and images.

## Features

- **Bilingual support**: Arabic (RTL) and English (LTR) with instant language toggle (EN / ع)
- **Authentication**: Login & Register modals with email, password, phone, show/hide password
- **Checkout popup**: 3-step flow (Payment → Documents → Confirm)
- **Business verification**: Full name, partner name, CR number, freelance certificate, store images, product images
- **File uploads**: JPG, PNG, PDF up to 10MB; preview thumbnails, reorder, delete
- **Admin panel**: Review verification packages at `/admin`
- **Privacy notice**: Bilingual notice describing data collection and retention

## Getting Started

### Prerequisites

- Node.js 18+
- npm or yarn

### Install

```bash
npm install
```

### Run

**Frontend (dev):**
```bash
npm run dev
```
Opens at http://localhost:5173

**Backend API (optional, for uploads/auth):**
```bash
npm run server
```
Runs at http://localhost:3001 (Vite proxies `/api` to it)

### Build

```bash
npm run build
npm run preview
```

## Project Structure

```
├── src/
│   ├── components/     # Header, AuthModal, CheckoutModal
│   ├── context/        # AuthContext
│   ├── hooks/          # useLanguage
│   ├── i18n/           # Translations (en, ar)
│   ├── pages/          # AdminPage
│   └── data/           # formSchema.json
├── server/             # Express API (auth, upload, checkout, admin)
└── public/
```

## Security Notes (Production)

- Use HTTPS/TLS for all pages
- Integrate PCI-compliant payment processor (Stripe, PayTabs, etc.)
- Add CAPTCHA/reCAPTCHA on login/register
- Use signed upload URLs for object storage
- Add virus scanning for uploads
- Implement proper rate limiting and authentication

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/auth/login | Login with email/password |
| POST | /api/auth/register | Register with email, password, phone |
| POST | /api/upload/document | Upload single document |
| POST | /api/upload/documents | Upload multiple documents |
| POST | /api/checkout/prepare | Save draft with documents |
| POST | /api/checkout/complete | Complete payment |
| GET | /api/admin/packages | List verification packages |
| POST | /api/admin/approve/:id | Approve package |
| POST | /api/admin/reject/:id | Reject with reason |
