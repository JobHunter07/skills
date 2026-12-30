---
name: jobhunter07-og-media
description: Create and debug JobHunter07 OG/Twitter cards, including the X card-cache trap. Use when tweeting/sharing any JobHunter07 link or changing share media.
category: marketing
---

# JobHunter07 OG Media
## Card spec
1200x630, code-generated, unique per site/post, sage/orange editorial, DM Serif headline, dark-square compass + wordmark + subline, proof strip, readable at X thumbnail size, <300KB, `summary_large_image`, og:image width/height/alt, twitter image/alt. Storybook story at full + 504px + 320px. Image QA full-size; no baked text clipped.
## The X cache trap (learned Dec 24, 2026)
X caches card data ~7 days keyed to canonical `og:url`; UTM/query strings are normalized/stripped, so a fresh utm URL does NOT bust the cache. Changing og:image alone won't show until recrawl. No public force-refresh/Card Validator preview.
## Fix pattern
Versioned image filename (`og-*-vN.png`) PLUS a never-seen path with its own og:url (e.g. jobhunter07.com/share/ -> og-root-v3.png, SEO canonical still home). Tweet that path. Fallback: attach the image natively.
## Verify first
Fetch as Twitterbot UA; check duplicate og tags and Cloudflare cf-cache-status before blaming cache.
