### ShopHub — Next.js E‑commerce UI Demo

A simple, responsive storefront UI built with Next.js App Router. It showcases a home page, product listing, product detail, and a cart with mock data only.

### Tech stack
- **Framework**: Next.js 15 (App Router, TypeScript)
- **UI**: Tailwind CSS v4
- **Icons**: lucide-react

### Prerequisites
- Node.js 18.18+ (Node 20+ LTS recommended)
- npm (comes with Node) or your preferred package manager

### Quick start
```bash
# Install dependencies
npm install

# Start the dev server (Turbopack)
npm run dev

# Build for production
npm run build

# Start production server (after build)
npm start
```

Open `http://localhost:3000` in your browser.

### Available scripts
- `npm run dev`: Start development server with Turbopack
- `npm run build`: Build the app
- `npm start`: Start the production server
- `npm run lint`: Run linting

### App routes
- `/` — Home
- `/products` — Product listing with filters, grid/list view, and pagination UI
- `/product/1` — Example product details page (dynamic route `product/[id]`)
- `/cart` — Shopping cart with quantity controls and order summary

Note: Navigation includes links like `/categories`, `/deals`, etc., which are placeholders and not implemented.

### Project structure (key files)
- `src/app/layout.tsx` — Root layout with `Navbar` and `Footer`
- `src/app/page.tsx` — Home
- `src/app/products/page.tsx` — Product listing
- `src/app/product/[id]/page.tsx` — Product details (mock)
- `src/app/cart/page.tsx` — Cart
- `src/components/Navbar.tsx`, `src/components/Footer.tsx`
- `src/app/globals.css` — Tailwind CSS setup

### Data and assets
- The UI uses inline mock data for products; there is no backend or API.
- Image paths referenced are placeholders; components render emoji/gradients if assets are missing.

