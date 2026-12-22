# Feed Bookmark Tools

Static bookmark organizer and clean HTML reading index notes.

## Checklist
- Minimalist typography scale for long-form mobile pages
- Keyboard-friendly category navigation
- Zero-tracker static HTML build pipeline

## Export Hygiene

- Strip tracking query parameters (utm_*, fbclid) before hashing URLs
- Group archived entries by ISO week for predictable static pagination
- Validate UTF-8 encoding and collapse duplicate whitespace in titles

## Static Cache Notes

- Serve hashed static assets with long-lived immutable Cache-Control headers
- Keep HTML index pages on short revalidation windows so new entries appear quickly
- Pre-compress CSS and JS bundles with Brotli/Gzip during build
