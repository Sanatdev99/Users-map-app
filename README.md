# United Logistics – Auto Shipping Website

Website for an auto transport company that ships cars across the 48 US states. Customers can get a quote, learn about services and read shipping guides.

**Live site:** [users-map-app.vercel.app](https://users-map-app.vercel.app)

## Features

- **Quote request form** in the hero section
- **ZIP and city autocomplete** for pickup and delivery: suggests matching US ZIP codes, cities and states as the customer types
- **Blog written in Markdown**: posts such as how to ship a car and what car shipping costs are loaded from `.md` files
- **Service, about and contact pages**
- **Trust sections**: how it works, why choose us and FAQ
- **Animations** with Framer Motion
- **Responsive design** for phones and desktop

## Tech stack

- Next.js (App Router) and TypeScript
- Tailwind CSS
- Framer Motion
- gray-matter, remark and react-markdown for the blog
- Deployed on Vercel

## Project structure

```
app/            Pages: home, services, about, contact, blog, blog/[slug]
components/
  home/         Hero with quote form, services, how it works, FAQ
  layout/       Navbar and footer
lib/            ZIP autocomplete hook, blog post loader
content/        Blog posts in Markdown
```

## Run locally

```bash
npm install
npm run dev
```

Then open http://localhost:3000.

## Author

Built by [Sanat Abdalov](https://www.linkedin.com/in/sanat-abdalov-03b488192). Portfolio: [sanatdev99.github.io](https://sanatdev99.github.io)
