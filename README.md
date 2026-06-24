# AI-Assisted Cross-Functional BI Dashboard — Neon-Only Deployment v7

## What was fixed
This version has a single self-contained `app.py`. It **does not import `bi_pipeline` or any `src` module**, so it cannot fail with `ModuleNotFoundError: No module named bi_pipeline`.

At runtime the application:
1. reads Streamlit Secrets,
2. connects to Neon PostgreSQL,
3. retrieves tables using `SELECT * FROM schema.table`,
4. builds analytics in Python/Pandas, and
5. renders the dashboard.

There is **no CSV reader, ZIP uploader, or local data fallback**.

## Deploy to Streamlit Cloud
1. Create a new empty GitHub repository.
2. Upload every item inside this folder to the repository root.
3. Set Streamlit Cloud **Main file path** to `app.py`.
4. Paste your real Neon credentials in **App settings → Secrets** using `.streamlit/secrets.toml.example`.
5. Click **Clear cache and reboot**.

## Required Neon core tables
- `sales.orders`
- `sales.order_items`
- `products.products`
- `core.dim_brand`
- `core.dim_category`

Optional domain tables enable additional visuals but do not prevent the core dashboard from loading.

## Important
Never put the real password in GitHub. Use Streamlit Secrets only.

## v8 UI and Duplicate-Element Fix
- Added explicit unique keys to every Plotly chart to prevent `StreamlitDuplicateElementId`.
- Added extra top spacing so the dashboard heading is not hidden behind the Streamlit header.
- Revised the Executive Overview KPI row so it complements, rather than repeats, the global KPI cards.
