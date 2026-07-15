# HOODRICCH Development Guide

## Setup Instructions

### 1. Database Setup

**Install PostgreSQL** (if not already installed):
- Windows: Download from https://www.postgresql.org/download/windows/
- macOS: `brew install postgresql`
- Linux: Follow https://www.postgresql.org/download/linux/

**Create a database**:
```bash
createdb hoodricch
```

**Update DATABASE_URL in .env.local**:
```
DATABASE_URL="postgresql://username:password@localhost:5432/hoodricch"
```

### 2. Initialize Database Schema

```bash
npm run db:push
```

### 3. Seed Sample Data (Optional)

```bash
npm run db:seed
```

### 4. Set Up Authentication

Generate NextAuth secret:
```bash
openssl rand -base64 32
```

Add to `.env.local`:
```
NEXTAUTH_SECRET="<generated-secret>"
```

### 5. Configure Payment Gateways

#### Stripe
1. Sign up at https://stripe.com
2. Get API keys from Dashboard
3. Add to `.env.local`:
```
NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY="pk_test_..."
STRIPE_SECRET_KEY="sk_test_..."
```

#### Paystack
1. Sign up at https://paystack.com
2. Get API keys from Settings
3. Add to `.env.local`:
```
NEXT_PUBLIC_PAYSTACK_PUBLIC_KEY="pk_test_..."
PAYSTACK_SECRET_KEY="sk_test_..."
```

### 6. Configure Image Uploads

#### Cloudinary
1. Sign up at https://cloudinary.com
2. Get credentials from Dashboard
3. Add to `.env.local`:
```
NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME="your-cloud-name"
CLOUDINARY_API_KEY="your-api-key"
CLOUDINARY_API_SECRET="your-api-secret"
```

### 7. Configure Email

#### SendGrid
1. Sign up at https://sendgrid.com
2. Create API key
3. Add to `.env.local`:
```
SENDGRID_API_KEY="SG...."
SENDER_EMAIL="noreply@hoodricch.com"
```

## Development Workflow

### Hot Reload
The development server includes hot reload. Just save files to see changes.

### Database Management

**View database**:
```bash
npm run db:studio
```

**Push schema changes**:
```bash
npm run db:push
```

**Generate Prisma client**:
```bash
npm run generate
```

### Linting

```bash
npm run lint
```

## Project Structure Explanation

### `/app`
- Main application files using Next.js App Router
- `/api` - REST API endpoints
- Page components

### `/components`
- Reusable React components
- `/sections` - Page section components

### `/lib`
- Prisma client setup
- NextAuth configuration
- Utilities

### `/stores`
- Zustand stores for state management
- `auth.ts` - Authentication state
- `cart.ts` - Shopping cart state
- `ui.ts` - UI state (modals, menus, etc.)

### `/hooks`
- Custom React hooks
- `useAsync` - Async operation handling
- `useLocalStorage` - Browser storage
- `useDebounce` - Debouncing

### `/types`
- TypeScript type definitions
- Interfaces for all data models

### `/utils`
- `helpers.ts` - General utility functions
- `api.ts` - API response formatting
- `validation.ts` - Form validation

## Best Practices

### Code Quality
- Use TypeScript for type safety
- Follow ESLint rules
- Write reusable components
- Keep components small and focused

### Performance
- Use `next/image` for images
- Implement lazy loading
- Code split appropriately
- Optimize database queries

### Security
- Never commit `.env` files
- Validate all user inputs
- Use prepared statements (Prisma handles this)
- Sanitize user-generated content

### Testing
- Write unit tests for utilities
- Write integration tests for API routes
- Test forms with React Testing Library

## Common Tasks

### Add a new page
1. Create file in `/app` with route
2. Export default component
3. Add metadata for SEO

### Add a new API endpoint
1. Create file in `/app/api`
2. Export GET, POST, PUT, DELETE functions as needed
3. Use Prisma for database operations

### Add a new component
1. Create in `/components`
2. Make it reusable
3. Add TypeScript types
4. Export from index file if needed

### Add a new database model
1. Update `prisma/schema.prisma`
2. Run `npm run db:push`
3. Generate client: `npm run generate`

## Troubleshooting

### Database Connection Issues
- Check DATABASE_URL format
- Ensure PostgreSQL is running
- Verify database exists

### Port 3000 Already in Use
```bash
npx kill-port 3000
npm run dev
```

### Prisma Client Not Found
```bash
npm run generate
npm install
```

### Node Modules Issues
```bash
rm -rf node_modules package-lock.json
npm install
```

## Performance Tips

1. **Use React.memo** for expensive components
2. **Implement pagination** instead of infinite scroll for large datasets
3. **Optimize images** with next/image
4. **Cache API responses** appropriately
5. **Monitor Core Web Vitals** with Lighthouse
6. **Use Suspense** and dynamic imports
7. **Implement request deduplication**

## Security Checklist

- [ ] Environment variables are never exposed
- [ ] User inputs are validated
- [ ] Database queries use parameterized queries (Prisma)
- [ ] Passwords are hashed with bcrypt
- [ ] HTTPS is enforced in production
- [ ] CORS is properly configured
- [ ] Rate limiting is implemented
- [ ] SQL injection is prevented
- [ ] XSS protection is enabled
- [ ] CSRF tokens are used

## Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [Prisma Documentation](https://www.prisma.io/docs)
- [Tailwind CSS](https://tailwindcss.com/docs)
- [NextAuth.js](https://next-auth.js.org)
- [Stripe API](https://stripe.com/docs/api)
- [Framer Motion](https://www.framer.com/motion)

## Support

For questions or issues, please refer to the main README or create an issue on GitHub.
