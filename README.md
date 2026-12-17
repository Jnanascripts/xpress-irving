# Grade Xpress

Python HAC portal. Render build: `python -m zipfile -e app.zip app`. Start: `python app/server.py`. Health check: `/healthz`. Use Python 3, one Free Web Service instance. HTTPS and origin configuration are handled by RENDER_EXTERNAL_URL. The password is forwarded to HAC and not saved. Upstream cookies and academic records remain in temporary memory and expire. The app archive includes the full server code and website. `site.zip` preserves the previous static build for rollback.
