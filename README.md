# GLITCH HUNTER — Backend deployment package

This package upgrades the uploaded V1 starter with a working FastAPI application and a Supabase REST connection.

## Included now
- FastAPI app with `/`, `/health`, `/docs`, `/api/v1/products`, `/api/v1/price-observations`, and `/api/v1/config-status`.
- Supabase REST connection using the **anon/public key** and existing table SELECT policies.
- Dockerfile that honours the hosting provider's `PORT` environment variable.
- Render Blueprint (`render.yaml`) for a low-cost container deployment.
- CORS configuration and safe configuration-status endpoint (secret values are never returned).

## Important limitations
- This is a read-only API foundation. It does not yet implement user login, user-owned writes, scheduled price polling, deal scoring, Telegram delivery, or iPhone push delivery.
- Amazon/Flipkart connectors remain disabled placeholders. Live ingestion requires official API access and approved credentials.
- The backend expects tables named `products` and `price_observations`. If your Supabase schema uses different names or columns, adjust the table settings or API mapping after checking Table Editor.
- Before public production use, add Supabase JWT verification, user-level authorization, rate limiting, monitoring, privacy policy, terms, deletion workflow, and security review.

## Deploy to Render from iPhone
1. Create a GitHub repository and upload the contents of this folder (not the ZIP itself).
2. In Render, choose **New + → Blueprint** and connect the GitHub repository.
3. Render detects `render.yaml`; create the `glitch-hunter-api` service.
4. In the service's Environment settings, set `SUPABASE_URL` and `SUPABASE_ANON_KEY` from Supabase Project Settings → API.
5. Use the Supabase **anon/public** key only. Never put `service_role` in this API or GitHub.
6. After deploy, open `https://YOUR-SERVICE.onrender.com/health`; expected database value is `connected`.
7. Test `/docs` and `/api/v1/products`.

## Local run
```bash
cd backend
pip install -r requirements.txt
uvicorn app.main:app --reload
```

Set `SUPABASE_URL` and `SUPABASE_ANON_KEY` before testing database routes.
