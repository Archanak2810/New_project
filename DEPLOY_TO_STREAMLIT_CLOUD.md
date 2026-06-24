# Deployment Steps

1. Extract the ZIP.
2. Create a new empty GitHub repository.
3. Upload the entire extracted folder content — do not upload `app.py` alone.
4. In Streamlit Cloud select the repository and `app.py`.
5. Add the `[postgres]` values in **Secrets**.
6. Deploy and choose **Clear cache and reboot**.

Expected sidebar status: **Live Neon connection verified**.

If it fails, first run `database/00_verify_neon_connection.sql` in the Neon SQL Editor.
