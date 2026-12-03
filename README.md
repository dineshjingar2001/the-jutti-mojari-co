# THE JUTTI MOJARI CO. — B2B Wholesale Website

Redesigned static B2B wholesale catalog ready for **GitHub Pages** (`https://www.thejuttimojarico.com/`).

## What Was Upgraded
- **Accurate SKU & Photo Mapping (6 Clean SKUs):**
  - `JMC-01` — **Rang Stripe** (`images/product-1.jpg`)
  - `JMC-02` — **Silver Mist** (`images/product-2.jpg`)
  - `JMC-03` — **Black Pattern** (`images/product-3.jpg`, cropped & retouched)
  - `JMC-04` — **Rangoli** (`images/product-4.jpg`, trimmed grey borders)
  - `JMC-05` — **Blue Rust** (`images/product-5.jpg`, trimmed grey borders)
  - `JMC-06` — **Emerald** (`images/product-6.jpg`, trimmed borders)
  - Removed duplicate `product-7.jpg` for a balanced 3×2 desktop / 2×3 tablet grid.
- **B2B Wholesale Features:**
  - Interactive **Product Spec Sheet Modal** with upper/lining/sole details, size curves, and lead times.
  - **SKU Shortlist ("+ Shortlist")** to bundle multiple designs into one quote inquiry.
  - **Pre-filled WhatsApp SKU Buttons** (`+91 88754 46178`) + structured **Wholesale Quote & Price List Form** (WhatsApp & Email).
  - **4-Pair Sample Box** offer (credited on first 50-pair bulk order), **50 / 100 / 250+ Pair Volume Tiers**, and **Standard 25-Pair Carton Size Chart**.
  - **Printable Wholesale Line Sheet** (`Print Line Sheet` button -> clean PDF export).
  - Responsive **Mobile Navigation Drawer** (`Menu ☰`) and non-overlapping WhatsApp button.
- **SEO & Discovery:**
  - Dedicated SEO landing pages: `jalore-jutti-wholesale.html` and `private-label-jutti-manufacturer.html`.
  - Fixed `www` canonical consistency across `sitemap.xml`, `robots.txt`, and HTML pages.
  - Added `Organization` + `LocalBusiness` + `FAQPage` JSON-LD schema, `favicon.svg`, and `images/og-banner.jpg`.

## Optional Customizations Before Deploying
1. **Show Public Prices (Optional):** In `index.html`, change `const SHOW_PUBLIC_PRICES = false;` to `true` and update `priceTierText` on each SKU if you want public ₹/pair rates displayed on cards.
2. **Domain Email & GSTIN:** Search `NOTE FOR OWNER` in `index.html` to add your street address, GSTIN, and custom domain email (e.g., `wholesale@thejuttimojarico.com`).
3. **Deploy to GitHub Pages:** Copy all files in this folder (excluding `_backup_original`) into your GitHub Pages repository root and push to `main`.
