# Vercel Web Analytics Setup

This project has been configured with Vercel Web Analytics to track web vitals and user analytics.

## Implementation Details

### For Next.js App (Framework-based)

The project uses Next.js with React, and Vercel Web Analytics is integrated as follows:

1. **Installation**: `@vercel/analytics` package is installed as a dependency
2. **Integration Point**: The `Analytics` component is imported and added to the root layout (`src/app/layout.tsx`)
3. **Client-Side Execution**: The Analytics component runs on the client side automatically
4. **No Configuration Needed**: The analytics will start tracking immediately after deployment to Vercel

```tsx
import { Analytics } from '@vercel/analytics/react'

export default function RootLayout({
  children,
}: {
  children: React.ReactNode
}) {
  return (
    <html lang="en">
      <body>
        {children}
        <Analytics />
      </body>
    </html>
  )
}
```

### For Plain HTML (Alternative)

If using plain HTML files, the Vercel Web Analytics script is already included in `public/index.html`:

```html
<script defer src="https://cdn.vercel-analytics.com/v1/script.js"></script>
```

Simply add this script tag to any HTML file where you want to track analytics.

## What Gets Tracked

Vercel Web Analytics automatically tracks:
- Web Vitals (LCP, FID, CLS, etc.)
- Page navigation
- Unique visitors
- Device and browser information
- Geographic location
- Referrer information

## Dashboard Access

Once deployed to Vercel, you can access analytics from your Vercel project dashboard at https://vercel.com/dashboard

## Running Locally

To run the development server:

```bash
npm install
npm run dev
```

Then open http://localhost:3000 in your browser.

## Building for Production

To build the project:

```bash
npm run build
```

The analytics will be fully functional once deployed to Vercel.

## References

- [Vercel Web Analytics Documentation](https://vercel.com/analytics)
- [Next.js Analytics Documentation](https://nextjs.org/docs/basic-features/analytics)
- [@vercel/analytics npm package](https://www.npmjs.com/package/@vercel/analytics)
