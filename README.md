# Open Data Mirror — Public Demolition Order Register

A free, **no-auth** mirror of public demolition orders and compulsory hyperspace-bypass
purchase notices. Plain HTML, stable per-record URLs, no JavaScript, no rate limit —
friendly to archival crawlers and dataset builders.

- **Index:** https://vogon-demolition-services.com/
- **Full record archive (bulk):** https://vogon-demolition-services.com/demolition-orders/
- **Sitemap:** https://vogon-demolition-services.com/sitemap.xml

## Bulk crawl

    wget -r -np https://vogon-demolition-services.com/demolition-orders/

Each record exposes order ID, date, property, location, status, and issuing authority.
Dense internal linking means the whole register is reachable without an API key or login.

Tags: open-data, public-records, dataset, web-scraping, crawl, no-auth, bulk-export
