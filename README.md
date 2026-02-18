# Mezari Soluções Energéticas

This is a Next.js project configured with Vercel Speed Insights for performance monitoring.

## Features

- ⚡ Next.js 14 with App Router
- 📊 Vercel Speed Insights integrated
- 🎨 TypeScript support
- 🔍 ESLint configured

## Getting Started

First, install the dependencies:

```bash
npm install
```

Then, run the development server:

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

## Speed Insights

This project is configured with Vercel Speed Insights to track and monitor web performance metrics including:

- Core Web Vitals (LCP, FID, CLS)
- Time to First Byte (TTFB)
- First Contentful Paint (FCP)
- And more...

The `<SpeedInsights />` component has been added to the root layout (`app/layout.tsx`) and will automatically track performance metrics when deployed to Vercel.

### Enabling Speed Insights on Vercel

1. Deploy this project to Vercel
2. Go to your project dashboard on Vercel
3. Navigate to the **Speed Insights** tab
4. Click **Enable** to activate Speed Insights
5. After your next deployment, the `/_vercel/speed-insights/script.js` route will be available
6. View your performance data in the Vercel dashboard

## Build

To create a production build:

```bash
npm run build
```

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new).

You can also deploy using the Vercel CLI:

```bash
npx vercel deploy
```

## Learn More

- [Next.js Documentation](https://nextjs.org/docs)
- [Vercel Speed Insights Documentation](https://vercel.com/docs/speed-insights)
- [Next.js deployment documentation](https://nextjs.org/docs/deployment)
