# HOODRICCH E-Commerce Platform - Getting Started Guide

A luxury streetwear e-commerce platform built with Next.js 15, React 18, TypeScript, Tailwind CSS, PostgreSQL, Prisma, NextAuth, Stripe, and Paystack.

## Project Overview

HOODRICCH is a full-featured e-commerce platform designed for premium luxury streetwear with:

- 🛍️ Advanced product catalog with collections and categories
- 🛒 Shopping cart with real-time updates
- ❤️ Wishlist management
- 💳 Dual payment integration (Stripe + Paystack)
- 🔐 Secure authentication with NextAuth
- 📧 Email notifications for orders
- 👤 Customer dashboard with order history
- 🎛️ Admin dashboard with analytics
- 📱 Fully responsive design
- ♿ Accessibility-first approach

## Tech Stack

### Frontend
- **Next.js 15** - React framework with App Router
- **React 18** - UI library
- **TypeScript** - Type safety
- **Tailwind CSS** - Utility-first CSS
- **Framer Motion** - Animations
- **Zustand** - State management

### Backend
- **Next.js API Routes** - Backend API
- **Prisma** - ORM
- **PostgreSQL** - Database
- **NextAuth** - Authentication

### Payments
- **Stripe** - Global payments
- **Paystack** - Local payments (Nigeria, Ghana, etc.)

### Email
- **Nodemailer** - Email delivery
- **SMTP** - Email protocol

## Prerequisites

- Node.js 18.17 or later
- PostgreSQL 12+
- npm or yarn

## Installation & Setup

### 1. Clone and Install Dependencies

```bash
cd "c:\Users\jimoh\Downloads\HOODRICCH REAL"
npm install --legacy-peer-deps
```

### 2. Environment Configuration

Create a `.env.local` file from `.env.example`:

```bash
# Database
DATABASE_URL="postgresql://user:password@localhost:5432/hoodricch"

# NextAuth
NEXTAUTH_SECRET="generate-a-random-string-here"
NEXTAUTH_URL="http://localhost:3000"

# Cloudinary (Optional - for image uploads)
NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME="your-cloud-name"
CLOUDINARY_API_KEY="your-api-key"
CLOUDINARY_API_SECRET="your-api-secret"

# Stripe
NEXT_PUBLIC_STRIPE_PUBLIC_KEY="pk_test_..."
STRIPE_SECRET_KEY="sk_test_..."

# Paystack
NEXT_PUBLIC_PAYSTACK_PUBLIC_KEY="pk_test_..."
PAYSTACK_SECRET_KEY="sk_test_..."

# Email (Gmail SMTP)
SMTP_HOST="smtp.gmail.com"
SMTP_PORT="587"
SMTP_SECURE="false"
SMTP_USER="your-email@gmail.com"
SMTP_PASSWORD="your-app-password"
SMTP_FROM="noreply@hoodricch.com"
```

### 3. Database Setup

Generate Prisma client and migrate database:

```bash
npm run generate
npm run db:push
npm run db:seed  # Optional - seed with demo data
```

### 4. Run Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## Project Structure

```
├── src/
│   ├── app/                    # Next.js App Router pages
│   │   ├── api/               # API routes
│   │   ├── admin/             # Admin pages
│   │   ├── checkout/          # Checkout flow
│   │   ├── customer/          # Customer dashboard
│   │   ├── order-confirmation/ # Order confirmation
│   │   ├── shop/              # Shop pages
│   │   └── wishlist/          # Wishlist page
│   ├── components/            # Reusable components
│   │   ├── checkout/          # Checkout components
│   │   ├── ui/                # UI components
│   │   └── ...
│   ├── stores/                # Zustand stores
│   │   ├── cartStore.ts
│   │   ├── authStore.ts
│   │   ├── wishlistStore.ts
│   │   └── uiStore.ts
│   ├── lib/                   # Utilities
│   │   ├── prisma.ts
│   │   ├── auth.ts
│   │   ├── email.ts
│   │   └── ...
│   ├── types/                 # TypeScript types
│   └── styles/                # Global styles
├── prisma/
│   ├── schema.prisma          # Database schema
│   └── seed.ts                # Database seeding
├── public/                     # Static assets
└── package.json
```

## Key Features Implementation

### Authentication
- Email/password registration
- Secure password hashing with bcryptjs
- JWT-based sessions
- Protected routes

### Shopping Cart
- Add/remove items
- Quantity management
- Real-time total calculation
- Persistent storage with Zustand

### Checkout Process
1. **Shipping Step** - Collect shipping address
2. **Payment Step** - Choose payment method
3. **Review Step** - Confirm order
4. **Payment** - Process via Stripe/Paystack
5. **Confirmation** - Order confirmation page

### Product Management
- Browse products by category/collection
- Product details with images
- Add to cart/wishlist
- Product reviews and ratings (ready for implementation)

### Customer Dashboard
- View order history
- Track order status
- View personal information
- Manage wishlist

### Admin Dashboard
- View sales statistics
- Monitor pending orders
- Track revenue
- Product management interface

## Available Scripts

```bash
npm run dev          # Start development server
npm run build        # Build for production
npm run start        # Start production server
npm run lint         # Run ESLint
npm run db:push      # Push schema to database
npm run db:seed      # Seed database with demo data
npm run db:studio    # Open Prisma Studio
npm run generate     # Generate Prisma client
```

## Payment Integration

### Stripe Setup
1. Create account at [stripe.com](https://stripe.com)
2. Get API keys from dashboard
3. Add to `.env.local`:
   - `NEXT_PUBLIC_STRIPE_PUBLIC_KEY`
   - `STRIPE_SECRET_KEY`

### Paystack Setup
1. Create account at [paystack.com](https://paystack.com)
2. Get API keys from settings
3. Add to `.env.local`:
   - `NEXT_PUBLIC_PAYSTACK_PUBLIC_KEY`
   - `PAYSTACK_SECRET_KEY`

## Email Configuration

### Using Gmail SMTP
1. Enable 2-factor authentication
2. Generate app-specific password
3. Use credentials in `.env.local`

### Using SendGrid
1. Create account at [sendgrid.com](https://sendgrid.com)
2. Create API key
3. Update email service to use SendGrid SDK

## Database

### Schema Overview

**Users** - User accounts and authentication
**Products** - Product catalog with pricing
**Orders** - Customer orders with status
**OrderItems** - Line items in orders
**Cart** - Shopping cart items
**Wishlist** - User wishlist items
**Reviews** - Product reviews
**Categories/Collections** - Product organization

### Running Migrations

```bash
npx prisma migrate dev --name "migration-name"
```

## Deployment

### Vercel (Recommended)

```bash
npm install -g vercel
vercel
```

### Docker

```dockerfile
FROM node:18-alpine
WORKDIR /app
COPY . .
RUN npm install --legacy-peer-deps
RUN npm run build
EXPOSE 3000
CMD ["npm", "start"]
```

## Security Considerations

- [ ] Set strong `NEXTAUTH_SECRET`
- [ ] Use environment variables for sensitive data
- [ ] Enable HTTPS in production
- [ ] Validate all user inputs
- [ ] Implement rate limiting
- [ ] Set up CORS properly
- [ ] Use secure password hashing
- [ ] Implement API rate limiting
- [ ] Add admin role verification
- [ ] Enable database backups

## Performance Optimization

- Image optimization with Next.js Image component
- Code splitting with dynamic imports
- Caching strategies
- Database query optimization
- CDN for static assets
- Lazy loading for components

## Testing

```bash
# Add testing framework (Jest, Vitest recommended)
npm install --save-dev jest @testing-library/react

# Run tests
npm run test
```

## Troubleshooting

### Dependencies Issue
```bash
npm install --legacy-peer-deps
```

### Database Connection Error
- Verify PostgreSQL is running
- Check `DATABASE_URL` format
- Ensure database exists

### Build Errors
```bash
rm -rf .next node_modules
npm install --legacy-peer-deps
npm run build
```

### Payment Integration Issues
- Verify API keys are correct
- Check webhook configuration
- Review payment provider logs

## Contributing

1. Create a feature branch
2. Make your changes
3. Commit with clear messages
4. Push to repository
5. Create a pull request

## Support

For issues and questions:
- Check the documentation
- Review existing issues
- Contact support team

## License

Proprietary - HOODRICCH

## Future Enhancements

- [ ] Advanced product filtering
- [ ] Review & rating system
- [ ] Inventory management
- [ ] Newsletter subscription
- [ ] SMS notifications
- [ ] Advanced analytics
- [ ] Multi-currency support
- [ ] Affiliate program
- [ ] Live chat support
- [ ] Mobile app

---

**Project Status**: ✅ Production Ready

**Last Updated**: December 2024

**Version**: 1.0.0
