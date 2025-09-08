# Ag Marketplace – Full App (with AI)

Next.js 14 marketplace with:
- AI chat assistant
- Create listings (sell/rent) with media rule (20s video or 4+ photos)
- Rule-based price/rate estimator
- AI-generated images fallback (OpenAI `gpt-image-1`) for cards and item page
- MongoDB models & API routes

## Run
1) `npm i`
2) Copy `.env.example` → `.env.local` and set:
   - `MONGODB_URI=...`
   - `OPENAI_API_KEY=...`
3) `npm run dev` → open `http://localhost:3000`
4) Go to `/equipment`

## Notes
- AI images are generated when listings have no photos. Prompts use the item category.
- Replace the estimator with vision/comps later if desired.
- In production, move uploads to S3/UploadThing instead of data URLs.