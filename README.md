# Dan Gatobu

**Software engineer in Nairobi. Backend, AI systems and automation.**

I build APIs, SaaS platforms and automation pipelines in Python and TypeScript, and I keep them running after launch.

[Portfolio](https://meetdan.vercel.app) · [LinkedIn](https://www.linkedin.com/in/dan-gatobu-012544214/) · [Upwork](https://www.upwork.com/freelancers/~01128993ebc1bd665b) · [LogPose](https://logposervices.com)

---

## LogPose: web scraping API

My main product, built solo. One API for e-commerce, business, search, social, real estate and travel data.

```bash
curl -G https://api.logposervices.com/api/v1/ecommerce/amazon/smart \
  -H "Authorization: Bearer $LOGPOSE_API_KEY" \
  --data-urlencode "url=https://www.amazon.com/s?k=headphones"
```

You get a `job_id` back. Poll for the result, wait on it, or have it sent to your webhook.

**Covers** Amazon, eBay, Etsy, Shopify, Alibaba, Google Search, Google Maps, Yellow Pages, Crunchbase, Instagram, TikTok, Facebook, Zillow, Realtor.com, Booking.com and TripAdvisor.

**Under the hood:** FastAPI, an async job queue with priorities and resumable jobs, a managed proxy pool, API keys, credit billing, and monitoring workers. React frontend. Runs on a VPS behind nginx and Cloudflare.

[API docs](https://logposervices.com/docs) · [Blog](https://logposervices.com/blog)

## Free tools

Free to use in the browser.

| Tool | What it does |
|---|---|
| [PDF Workshop](https://www.pdfworkshop.sbs) | Merge, split, compress, protect and convert PDFs |
| [AllTools](https://www.alltools.sbs) | Calculators, image tools and unit converters |
| [DevToolss](https://devtoolss.sbs) | JSON formatter, regex tester, JWT decoder, Base64 |
| [MPY3JUICES](https://www.mp3juices.sbs) | Convert, trim, merge and compress audio and video |

## What I've worked on

- Features and reliability on an enterprise SaaS platform: Next.js, FastAPI, PostgreSQL with pgvector, Redis, AWS
- Multi-tenant email infrastructure on Microsoft 365 and Azure, across 130+ tenants
- AI automations with LangChain agents and human approval in Slack
- Data pipelines handling 200,000+ records

## Stack

| | |
|---|---|
| **Languages** | Python, TypeScript, JavaScript, SQL, C#, Dart |
| **Backend** | FastAPI, Django, Flask, Celery, WebSockets |
| **Frontend** | React, Next.js, Tailwind CSS |
| **Data** | PostgreSQL, pgvector, Redis, MongoDB, Supabase, Qdrant |
| **Cloud** | AWS, Azure, GCP, Docker, nginx, Cloudflare, Vercel |
| **AI and automation** | OpenAI, Anthropic, LangChain, RAG, n8n, Zapier, GoHighLevel |

## Work with me

Need an API, a scraper or an automation built? Message me on [Upwork](https://www.upwork.com/freelancers/~01128993ebc1bd665b) or [LinkedIn](https://www.linkedin.com/in/dan-gatobu-012544214/).
