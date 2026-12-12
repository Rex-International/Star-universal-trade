# SUT Home, Product Grid and Admin Search Update

## Included in this source update
- Added a homepage search bar between the existing hero/introduction and the Categories section, so it appears before Categories.
- Added product-name suggestions from product and store names already loaded by the frontend.
- Added normalized case/accent-insensitive and token-prefix matching for the existing product search.
- Reworked product cards to show product title first, image second, price, dynamically resolved store name, then Contact Seller and Share actions.
- Responsive product grid: 2 columns on small mobile, 3 on tablet, 4 on standard desktop and 5 on wider desktop.
- Moved the existing Create Store promotional wording to a promotion block within the homepage product feed; wording is preserved.
- Added a prominent MORE PRODUCTS link immediately before the site footer on the homepage.
- Added Admin Console search across accessible `profiles`, `stores` and `products` rows. It checks admin role and the existing re-authentication gate and relies on Supabase RLS. Results are capped at 1,000 fetched rows per table and 30 displayed matches per type.

## Not represented as completed
- Semantic/embedding search, image-based product search, AI intent understanding, personalized ranking/recommendations and robust multilingual synonym understanding are not implemented by this frontend-only update. They require a defined indexing/service strategy and likely schema or external-service work.
- Admin search pagination beyond the first 1,000 rows and a dedicated admin user-detail page are not included.
- Live Supabase queries, RLS policies, Cloudinary, WhatsApp contact flows and Vercel deployment have not been exercised in this build environment.

## Data and security
- No database schema or migration was changed.
- No existing product/store/profile records are modified or deleted.
- Admin search only runs after the existing admin re-authentication gate and remains subject to Supabase Row Level Security.
- Search results display only selected profile fields; authentication passwords/tokens are not requested or displayed.

## Static validation
- `node --check app.js` passed during packaging.

## Smart Search algorithm update — 2026-12-12
- Replaced basic token-prefix matching with a weighted hybrid client-side search scorer.
- Normalizes case, accents and punctuation; supports exact phrase, token, prefix, typo and adjacent-letter transposition matching.
- Adds a curated English/Kiswahili synonym map for common marketplace terms (for example simu/phone, viatu/shoes, nguo/clothes, begi/bag, kompyuta/laptop, samani/furniture, urembo/beauty, saa/watch, and bei/price).
- Searches product title, category, description, seller/store name, location and store description. Product descriptions are now retained in the in-memory catalog search record; the database is not modified.
- Searches matching active stores as well as products, and uses the same weighted matching functions to rank Admin Console results across users, stores and products.
- Adds dynamic autocomplete suggestions from loaded product/store names, curated category/product terms and the current device's recent search history.
- Adds natural-language price-intent parsing for common English and Kiswahili expressions such as “under 500000” and “chini ya 500000”.
- Adds minimum/maximum price, availability and best-match/price sorting controls to Products and Advanced Search.
- Adds local recommendations using the current device's saved and recently viewed product IDs. This history stays in browser localStorage and is not sent to sellers.
- Bumped the service-worker cache name so the revised app shell is fetched after an update.

## Smart Search scope and limits — be transparent
- This is a deterministic, no-per-search-AI-fee client-side hybrid search pass. Synonym expansion and query parsing provide semantic-like assistance, but this is not an embedding/vector semantic search model.
- True image recognition search and vector/embedding semantic retrieval are not included in this update. They require a separately selected vision/embedding model or service, indexing and a secure backend strategy; no external AI API or new recurring charge has been enabled.
- Public search currently ranks the catalog already loaded by the existing Supabase catalog loader (up to 300 published products and 200 active stores). Admin global search currently examines up to the first 1,000 RLS-accessible rows per table. Database-side full-text/trigram search and pagination are needed before treating these limits as suitable for a very large marketplace.
- Recommendations are private, device-local relevance suggestions based on saved/recent products; they are not global popularity rankings and do not use cross-user behavioral tracking.
- Live Supabase/RLS, real account search, Cloudinary image loading and production deployment have not been verified in this build environment. Run regression tests with a test admin and buyer account before deployment.
