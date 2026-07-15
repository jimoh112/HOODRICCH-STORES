# HOODRICCH - Premium Luxury Streetwear E-Commerce Platform

A production-ready luxury streetwear e-commerce website built with Next.js 15, React 18, TypeScript, Tailwind CSS, PostgreSQL, and Prisma ORM.

## Features

### Core Features
- 🛍️ **Product Catalog**: Full-featured product management with variants, colors, sizes
- 🛒 **Shopping Cart**: Real-time cart management with persistent storage
- ❤️ **Wishlist**: Save favorite products
- 👤 **User Accounts**: Registration, login, profile management
- 🔐 **Secure Checkout**: Multiple payment gateways (Stripe, Paystack, Apple Pay, Google Pay)
- 📱 **Responsive Design**: Mobile-first design for all devices
- 🌙 **Dark Mode**: Built-in dark mode support
- 📸 **Image Management**: Cloudinary integration for image uploads

### Shop Features
- Advanced product filtering and search
- Sort by price, popularity, newest
- Product badges (NEW, SALE, EXCLUSIVE, LIMITED)
- Quick view functionality
- Product reviews and ratings
- Related products

### Dashboard Features
- Order history and tracking
- Saved addresses
- Payment methods management
- Wishlist management
- Account settings
- Notification center

### Admin Dashboard
- Analytics and reporting
- Product management
- Inventory tracking
- Order management
- Customer management
- Coupon and discount management
- Support ticket system

## Tech Stack

### Frontend
- **Next.js 15**: React framework with App Router
- **React 18**: UI library
- **TypeScript**: Type safety
- **Tailwind CSS**: Utility-first CSS framework
- **Framer Motion**: Smooth animations
- **React Hook Form**: Form handling
- **Zustand**: State management
- **Lucide React**: Icon library

### Backend
- **Next.js API Routes**: REST API
- **Node.js**: Runtime
- **PostgreSQL**: Database
- **Prisma ORM**: Database client
- **NextAuth.js**: Authentication
- **bcryptjs**: Password hashing

### Third-Party Services
- **Stripe**: Payment processing
- **Paystack**: Payment processing (African markets)
- **Cloudinary**: Image storage and optimization
- **SendGrid**: Email notifications

## Project Structure

```
src/
├── app/                          # Next.js app directory
│   ├── api/                      # API routes
│   │   ├── products/            # Product endpoints
│   │   ├── cart/                # Cart endpoints
│   │   ├── auth/                # Authentication
│   │   └── orders/              # Order endpoints
│   ├── shop/                    # Shop pages
│   ├── collections/             # Collections pages
│   ├── about/                   # About page
│   ├── contact/                 # Contact page
│   ├── layout.tsx              # Root layout
│   └── page.tsx                # Homepage
├── components/                  # React components
│   ├── Header.tsx              # Navigation header
│   ├── Footer.tsx              # Footer
│   ├── Layout.tsx              # Main layout wrapper
│   ├── CartDrawer.tsx          # Cart drawer
│   └── sections/               # Page sections
│       ├── HeroBanner.tsx      # Hero section
│       └── FeaturedCollection.tsx # Featured products
├── hooks/                       # Custom React hooks
│   └── index.ts                # Reusable hooks
├── lib/                        # Utilities and configurations
│   ├── prisma.ts              # Prisma client
│   └── auth.ts                # NextAuth configuration
├── stores/                      # Zustand stores
│   ├── auth.ts                # Auth store
│   ├── cart.ts                # Cart store
│   └── ui.ts                  # UI store
├── styles/                      # Global styles
│   └── globals.css            # Tailwind styles
├── types/                       # TypeScript types
│   └── index.ts               # Type definitions
└── utils/                       # Utility functions
    ├── helpers.ts             # General helpers
    ├── api.ts                 # API utilities
    └── validation.ts          # Form validation

prisma/
├── schema.prisma              # Database schema
└── seed.ts                    # Database seeding

public/                         # Static assets
.env.example                   # Environment variables template
tailwind.config.ts             # Tailwind configuration
tsconfig.json                  # TypeScript configuration
next.config.ts                 # Next.js configuration
package.json                   # Dependencies
```

## Getting Started

### Prerequisites
- Node.js 18+
- PostgreSQL 12+
- npm or yarn

### Installation

1. **Clone the repository**
```bash
git clone <repository-url>
cd HOODRICCH
```

2. **Install dependencies**
```bash
npm install
```

3. **Set up environment variables**
```bash
cp .env.example .env.local
```

Edit `.env.local` and add your configuration:
```env
DATABASE_URL="postgresql://user:password@localhost:5432/hoodricch"
NEXTAUTH_SECRET="your-nextauth-secret"
NEXTAUTH_URL="http://localhost:3000"
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY="pk_test_..."
STRIPE_SECRET_KEY="sk_test_..."
```

4. **Set up the database**
```bash
npm run db:push
npm run db:seed
```

5. **Start the development server**
```bash
npm run dev
```

Visit [http://localhost:3000](http://localhost:3000) in your browser.

## Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm start` - Start production server
- `npm run lint` - Run ESLint
- `npm run db:push` - Push schema changes to database
- `npm run db:seed` - Seed database with sample data
- `npm run db:studio` - Open Prisma Studio
- `npm run generate` - Generate Prisma client

## API Endpoints

### Products
- `GET /api/products` - Get all products (with pagination, filtering)
- `POST /api/products` - Create product (admin only)
- `GET /api/products/[id]` - Get product details
- `PUT /api/products/[id]` - Update product (admin only)
- `DELETE /api/products/[id]` - Delete product (admin only)

### Cart
- `GET /api/cart` - Get user cart
- `POST /api/cart` - Add item to cart
- `DELETE /api/cart` - Remove item from cart

### Orders
- `GET /api/orders` - Get user orders
- `POST /api/orders` - Create order
- `GET /api/orders/[id]` - Get order details

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - User login
- `POST /api/auth/logout` - User logout

## Database Schema

The application uses PostgreSQL with Prisma ORM. Key models include:

- **User**: User accounts with authentication
- **Product**: Product catalog with variants
- **Category**: Product categories
- **Collection**: Product collections
- **Order**: Customer orders
- **CartItem**: Shopping cart items
- **Review**: Product reviews
- **Coupon**: Discount coupons
- **Address**: User addresses
- **PaymentMethod**: Saved payment methods

## Styling

The project uses Tailwind CSS with custom configuration:

- **Color Palette**: Black, White, Dark Gray, Light Gray, Metallic Silver
- **Typography**: Inter (sans-serif) and Playfair Display (serif)
- **Animations**: Smooth transitions and Framer Motion effects
- **Responsive**: Mobile-first approach with breakpoints

## Performance

- Optimized images with Next.js Image component
- Code splitting and lazy loading
- CSS-in-JS optimization with Tailwind
- Database query optimization with Prisma
- Caching strategies implemented
- Lighthouse score target: 95+

## Security

- CSRF protection with NextAuth
- XSS prevention with React
- SQL injection prevention with Prisma
- Secure password hashing with bcryptjs
- JWT-based sessions
- Environment variable protection
- Rate limiting (implement as needed)

## Deployment

### Vercel (Recommended)
1. Push code to GitHub
2. Connect repository to Vercel
3. Set environment variables in Vercel dashboard
4. Deploy

### Other Platforms
1. Build the application: `npm run build`
2. Set environment variables
3. Run: `npm start`

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Open a pull request

## License

This project is licensed under the MIT License.

## Support

For support, email hello@hoodricch.com or open an issue on GitHub.

## Roadmap

- [ ] Mobile app (React Native)
- [ ] AI-powered product recommendations
- [ ] Social commerce features
- [ ] Advanced analytics
- [ ] Multi-vendor support
- [ ] Subscription boxes
- [ ] AR product try-on
- [ ] Live shopping features

## Acknowledgments

- Built with Next.js and React
- Styled with Tailwind CSS
- Animations with Framer Motion
- Database with PostgreSQL and Prisma
