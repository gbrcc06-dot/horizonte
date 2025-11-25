# HORIZONTE - Sorvete e Açaí

## Overview
E-commerce website for HORIZONTE ice cream and açaí shop featuring a digital menu, shopping cart, WhatsApp order integration, and admin panel for product management.

## Tech Stack
- **Frontend**: React with TypeScript, TanStack Query, Wouter routing, Tailwind CSS, shadcn/ui
- **Backend**: Express.js with TypeScript
- **Database**: PostgreSQL with Drizzle ORM
- **Authentication**: Replit Auth (OpenID Connect)

## Project Structure
```
├── client/               # Frontend React application
│   ├── src/
│   │   ├── components/   # UI components
│   │   ├── pages/        # Page components (Home, Admin)
│   │   ├── hooks/        # Custom React hooks
│   │   └── lib/          # Utilities and context
├── server/               # Backend Express server
│   ├── routes.ts         # API endpoints
│   ├── storage.ts        # Database operations
│   └── replitAuth.ts     # Authentication setup
├── shared/               # Shared types and schemas
│   └── schema.ts         # Drizzle database schema
└── attached_assets/      # Static images and assets
```

## Key Features

### Customer Features
- Browse products by category (Sorvete/Açaí)
- Add products to cart with size and topping options
- WhatsApp order integration with formatted message
- Mobile-responsive design

### Admin Features (/admin)
- Authentication required (Replit Auth)
- Full CRUD for products
- Store settings management (WhatsApp number, store name, address, hours)

## Database Schema

### Products
- id, name, description, price (stored in cents), category, sizes (JSON), toppings (JSON), available, createdAt

### Store Settings
- id, whatsappNumber, storeName, storeAddress, storeHours, updatedAt

### Users (Replit Auth)
- id, email, firstName, lastName, profileImageUrl, createdAt, updatedAt

### Sessions
- sid, sess, expire

## API Endpoints

### Public
- `GET /api/products` - Get all products
- `GET /api/products/category/:category` - Get products by category
- `GET /api/products/:id` - Get single product
- `GET /api/settings` - Get store settings

### Protected (Requires Authentication)
- `GET /api/auth/user` - Get current user
- `POST /api/products` - Create product
- `PATCH /api/products/:id` - Update product
- `DELETE /api/products/:id` - Delete product
- `PATCH /api/settings` - Update store settings

### Auth Routes
- `GET /api/login` - Start login flow
- `GET /api/logout` - Logout
- `GET /api/callback` - OAuth callback

## Design Theme
- Primary: Purple (#7c3aed)
- Secondary: Gold (#eab308)
- Accent: Mint Green
- Font: Poppins

## Running the Application
The application runs on port 5000. Use `npm run dev` to start both frontend and backend.

## WhatsApp Integration
Orders are formatted with emojis and sent directly to the configured WhatsApp number. The message includes:
- Product names with category emojis (🥤 for açaí, 🍦 for sorvete)
- Quantities, sizes, and toppings
- Total price
