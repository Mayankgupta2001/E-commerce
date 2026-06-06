# CartWaapas 🛒🚀

**CartWaapas** is a powerful Shopify App designed for the Indian D2C market to recover abandoned carts using automated WhatsApp messages.

## 🌟 Features
- **Automated Abandoned Cart Recovery:** Send personalized WhatsApp messages to customers who leave without purchasing.
- **Shopify Integration:** Seamless sync with Shopify webhooks to track cart events.
- **WhatsApp Cloud API:** Reliable and scalable messaging via official Meta APIs.
- **Simple Dashboard:** Easy-to-use interface for store owners to track recovery stats.
- **MongoDB Database:** Efficient storage for cart data and message logs.

## 🛠 Tech Stack
- **Frontend/Backend:** [Next.js](https://nextjs.org/) (App Router)
- **Styling:** [Tailwind CSS](https://tailwindcss.com/) & [Shopify Polaris](https://polaris.shopify.com/)
- **Database:** [MongoDB](https://www.mongodb.com/)
- **APIs:** Shopify Admin API, WhatsApp Cloud API
- **Deployment:** Vercel

---

## 📅 60-Day Roadmap

### Phase 1: Setup & Core Integration (Days 1-20)
- [x] Initial Project Scaffolding (Next.js + Tailwind)
- [ ] Shopify App Registration & OAuth Flow
- [ ] MongoDB Connection & Schema Design
- [ ] Basic Dashboard UI using Shopify Polaris

### Phase 2: WhatsApp & Webhooks (Days 21-40)
- [ ] Integration with WhatsApp Cloud API
- [ ] Setup Shopify Webhooks (`carts/update`, `checkouts/create`)
- [ ] Message Template Design & Approval (Meta)
- [ ] Abandoned Cart Trigger Logic

### Phase 3: Analytics & Launch (Days 41-60)
- [ ] Conversion Tracking & Analytics Dashboard
- [ ] Beta Testing with Sample Shopify Stores
- [ ] Documentation & Support Setup
- [ ] Official Launch on Shopify App Store

---

## 🚀 Getting Started

### Prerequisites
- Node.js 20+
- Shopify Partner Account
- WhatsApp Business Account (Meta Developer Portal)
- MongoDB Connection URI

### Installation
1. Clone the repository:
   ```bash
   git clone <repo-url>
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Set up environment variables:
   Create a `.env.local` file with:
   ```env
   SHOPIFY_API_KEY=...
   SHOPIFY_API_SECRET=...
   MONGODB_URI=...
   WHATSAPP_TOKEN=...
   ```
4. Run the development server:
   ```bash
   npm run dev
   ```

---

## 📂 Project Structure
- `app/`: Next.js App Router (Pages & API)
- `components/`: Reusable UI components
- `lib/`: Utility functions (DB, API clients)
- `archive/`: Legacy e-commerce project files
