# SUT Smart Search — implementation record (12 December 2026)

## Implemented in this frontend update

1. **Hybrid relevance scoring:** weighted scoring across product title, category, description, seller/store name, location and store description.
2. **Text normalization:** case-insensitive, accent-insensitive and punctuation-insensitive matching.
3. **Typo tolerance:** prefix matching, edit-distance matching and adjacent-character transposition handling for common typing mistakes.
4. **English/Kiswahili related terms:** curated marketplace vocabulary for terms such as phone/simu, shoes/viatu, clothes/nguo, bag/begi, laptop/kompyuta, furniture/samani, beauty/urembo, watch/saa and price/bei.
5. **Natural-language price intent:** understands supported phrases such as “under 500000”, “below 500000”, “chini ya 500000”, “above 100000” and “between 100000 and 300000”.
6. **Autocomplete and recommended search terms:** generated from loaded product names, store names, curated category/product terms and the user's recent searches on the current device.
7. **Product and store discovery:** the public search results can show matching products and related active stores.
8. **Filters and ordering:** category, location, minimum/maximum price, availability and best-match/price ordering.
9. **Local recommendations:** ranking can use saved and recently viewed product IDs stored on the current device. This activity is not transmitted to sellers.
10. **Admin search:** uses the same weighted search scorer to rank accessible users, stores and products after the existing admin verification gate. Supabase Row Level Security remains authoritative.
11. **Service-worker refresh:** cache key changed to force the new app shell to be fetched after deployment.

## Search algorithm outline

- Normalize the query and searchable fields.
- Expand recognized query terms with the maintained English/Kiswahili synonym map.
- Score exact phrases, exact tokens, prefixes and likely typos.
- Apply field weights so product title and store name matter more than incidental text.
- Apply explicit filters and natural-language price constraints.
- Sort by relevance, with price sorting available as an override.
- Generate suggestions from actual loaded catalogue labels, curated terms and device-local search history.

## Current boundaries — do not describe these as completed

- This is a deterministic frontend search engine. It does not call a paid AI API for each query.
- Synonym expansion and price-intent parsing offer semantic-like assistance, but **vector/embedding semantic search is not implemented**.
- **Image-based product recognition search is not implemented**. It needs a vision model/service and a secure server-side integration; no image model or recurring API cost has been enabled.
- The existing catalog loader currently fetches up to 300 published products and 200 active stores. Public search can only rank the records loaded into the browser.
- Admin search currently checks up to 1,000 accessible rows per table. Larger-scale search needs database-side full-text/trigram indexes, server-side pagination and a carefully reviewed RPC/API design.
- Search history and recommendations are device-local. They do not sync across devices and are not global popularity rankings.
- Live Supabase, RLS, Cloudinary, Admin account permissions and production Vercel deployment still require real-account acceptance testing.

## Manual acceptance checklist

- [ ] Search “simu” and confirm that phone/smartphone listings rank above unrelated products.
- [ ] Search “viatu” and confirm shoe listings are found.
- [ ] Test a common transposition typo such as “iphnoe” against an iPhone listing.
- [ ] Search “simu chini ya 500000” and confirm the maximum-price filter is applied.
- [ ] Confirm suggestions appear on Home, Products and Admin Search.
- [ ] Search a store name and confirm related active stores are shown.
- [ ] Test category, location, price, availability and sorting filters together.
- [ ] Open products, save favorites and revisit Products; confirm device-local recommendations change appropriately.
- [ ] With a verified admin test account, search a user, store and product; confirm unauthorized accounts cannot access Admin Search and RLS errors are handled.
- [ ] Confirm the existing product details, seller contact, Share, wishlist, upload, store management and messaging flows still work.
