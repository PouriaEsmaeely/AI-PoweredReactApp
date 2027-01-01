<div dir="rtl">

# AI-Powered React App

چت‌بات هوش مصنوعی و خلاصه‌ساز نظر محصولات، با فرانت React و سرور Express.

**توسعه‌دهنده ریپوی اصلی:** حسین عبدلی<br>
**تکنولوژی‌ها:** React، TypeScript، Tailwind CSS، Bun، Express، Prisma، MySQL

## امکانات

- **چت‌بات:** پاسخ به پرسش‌ها با OpenAI و نگه‌داشتن ادامه گفتگو
- **خلاصه نظرات:** خلاصه‌کردن نظر کاربران هر محصول با مدل محلی Ollama

</div>

## English

A full-stack TypeScript monorepo with an AI chatbot (OpenAI) and a product review summarizer (Ollama, `tinyllama`).

| Path | Contents |
|---|---|
| `packages/client` | React, Vite, Tailwind CSS, React Query |
| `packages/server` | Express, Prisma, MySQL, LLM client and prompts |

### Run locally

You need [Bun](https://bun.sh), a MySQL database and, for review summaries, [Ollama](https://ollama.com). Create `packages/server/.env`:

```
DATABASE_URL="mysql://user:password@localhost:3306/app"
OPENAI_API_KEY=""
HF_TOKEN=""
```

```bash
bun install
cd packages/server && bunx prisma migrate dev && cd ../..
bun run dev
```

The screen shows the chatbot by default. The review list is in `packages/client/src/components/reviews`.

### Credits

This is a fork of [ABDOLI-Hossein/AI-PoweredReactApp](https://github.com/ABDOLI-Hossein/AI-PoweredReactApp).
