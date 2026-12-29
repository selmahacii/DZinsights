# DZinsights

A dashboard for online shops in Algeria: sales, stock, customers and reviews.

<img src=".github/assets/poster.svg" width="100%" alt="DZinsights. A dashboard for online shops in Algeria: sales, stock, customers and reviews. See the sales and where they may go. See customers sorted into groups, and those who may leave. See the stock that will run out and the days that look odd.">

## How it works

1. See the sales and where they may go.
2. See customers sorted into groups, and those who may leave.
3. See the stock that will run out and the days that look odd.

## What is inside

- Revenue, stock, customers, reviews, anomalies and models pages
- Data model for sales, reviews, stock history and forecasts

<img src=".github/assets/screen.jpg" width="100%" alt="The forecast page. All figures are generated for the demo">

<sub>The forecast page. All figures are generated for the demo.</sub>

## Good to know

The figures are generated for the demo. No model is trained on real sales here.

## Run it

```bash
npm install
echo DATABASE_URL="file:./dev.db" > .env
npx prisma db push
npm run dev        # http://localhost:3000
```

These commands come from the project files. They have not been tested again for this page.

## Built with

Next.js, Prisma, SQLite, Recharts.

## Licence

See [LICENSE](LICENSE).

---

Made by [Selma Haci](https://github.com/selmahacii).
