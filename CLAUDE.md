# Claude Context File

## 🧠 Project Overview
Describe the project in 2–4 sentences:
- What it does
- Who it’s for
- Core value

Example:
This is a SaaS platform that helps eCommerce store owners optimize product pages using AI. It analyzes product descriptions, images, and pricing to increase conversion rates.

---

## 🏗️ Architecture
Explain structure clearly:

- Frontend: React (Next.js)
- Backend: Node.js (Express)
- Database: PostgreSQL
- APIs: Stripe, OpenAI

Folder structure:
- /app → frontend pages
- /api → backend routes
- /lib → shared utilities

---

## ⚙️ Key Concepts & Logic
Explain non-obvious logic:

- Sizing logic:
  - Tight fit: product ≤ 2cm larger than body
  - Loose fit: stretch applies at 80%
- AI scoring system:
  - Score = (CTR weight × 0.4) + (Conversion × 0.6)

---

## 📏 Coding Standards
Be VERY explicit:

- Use TypeScript everywhere
- Prefer functional components
- No inline styles (unless necessary)
- Naming:
  - camelCase for variables
  - PascalCase for components

---

## 🚫 Constraints / Rules
Prevent bad outputs:

- DO NOT rewrite entire files unless asked
- DO NOT introduce new dependencies without approval
- DO NOT change API contracts
- Keep functions under 50 lines where possible

---

## 🔌 Common Tasks
Guide Claude on what you’ll ask:

- "Add a new API endpoint"
- "Refactor this function for performance"
- "Fix bug in checkout flow"
- "Generate Shopify-compatible HTML"

---

## 📚 Examples
Show patterns:

### Example: API route
```ts
export async function POST(req: Request) {
  const body = await req.json();
  return Response.json({ success: true });
}
