# shox-projet

A Next.js application with Vercel Speed Insights integration.

## Features

- **Next.js 15** with App Router
- **TypeScript** support
- **Vercel Speed Insights** - Real-time performance monitoring
- **ESLint** configured for code quality

## Getting Started

### Prerequisites

- Node.js 18.17 or later
- npm, yarn, pnpm, or bun

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd shox-projet
```

2. Install dependencies:
```bash
npm install
# or
yarn install
# or
pnpm install
# or
bun install
```

### Development

Run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

### Build

Build the application for production:

```bash
npm run build
# or
yarn build
# or
pnpm build
# or
bun build
```

### Start Production Server

Start the production server:

```bash
npm start
# or
yarn start
# or
pnpm start
# or
bun start
```

## Vercel Speed Insights

This project is configured with Vercel Speed Insights to track performance metrics.

### Setup

1. **Enable Speed Insights in Vercel Dashboard**
   - Go to your project in the [Vercel Dashboard](https://vercel.com/dashboard)
   - Navigate to the **Speed Insights** tab
   - Click **Enable**

2. **Deploy to Vercel**
   ```bash
   vercel deploy
   ```

3. **View Analytics**
   - After deployment, visit your site to generate metrics
   - View the data in your project's **Speed Insights** tab on Vercel

### Implementation

The `SpeedInsights` component is integrated in the root layout (`src/app/layout.tsx`):

```tsx
import { SpeedInsights } from '@vercel/speed-insights/next'

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        {children}
        <SpeedInsights />
      </body>
    </html>
  )
}
```

Once deployed, the `/_vercel/speed-insights/script.js` script will be automatically loaded.

## Learn More

- [Next.js Documentation](https://nextjs.org/docs)
- [Vercel Speed Insights Documentation](https://vercel.com/docs/speed-insights)
- [Learn Next.js](https://nextjs.org/learn)

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new).

Check out the [Next.js deployment documentation](https://nextjs.org/docs/deployment) for more details.