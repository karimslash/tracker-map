# tracker-map

The map page for the tracker platform, published as a static site so it loads even when the
API is asleep or down. It calls the API by absolute URL, says what it is doing, and retries
with backoff. The button on the panel pings the API's health endpoint to wake it.

Usage: `https://karimslash.github.io/tracker-map/?token=<read token>&device=<device id>`

The page is generated from `internal/ingest/web/index.html` in the main repository; this
repository only publishes it.
