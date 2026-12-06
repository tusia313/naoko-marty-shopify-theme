# 🛍️ Naoko Marty – Custom Shopify Theme

A custom Shopify storefront theme built from scratch using **Liquid**, **custom CSS**, and **Shopify CLI**. I'm building a boutique fashion store inspired by the Polish brand NAOKO to deeply understand how Shopify themes, templates, and cart flows work under the hood.

> 🚧 **Status:** Work in Progress – actively developing and expanding toward Online Store 2.0 sections.

---

## 👀 First Look

### Product Page (`templates/product.liquid`)

![Naoko Marty Studio - Product Page First Look](first_look_1.png)

- Dynamic product rendering via Shopify's `product` object (`featured_image` with CDN `image_url` filter, `title`, `price | money`, `description`)
- Native `{% form 'product' %}` handling both multi-variant products (`<select name="id">`) and single-variant products (`<input type="hidden">`)
- Custom boutique UI with hand-drawn strawberry background pattern, soft blush palette (`#FDF5F7`), and burgundy accents (`#B21E35`)

### Cart Page (`templates/cart.liquid`)

![Naoko Marty Studio - Cart Page](card_page.png)

- Dynamic cart line items rendered with `cart.items` and `cart.total_price`
- Native form actions for quantity updates (`updates[]`), item removal (`url_to_remove`), and direct checkout redirect (`name="checkout"`)
- Compact, rounded card layout with localized PLN currency formatting

---

## 🛠️ Tech Stack & Workflow
* **Shopify:** Liquid, native product & cart templates, Online Store 2.0 (JSON templates & `{% schema %}` in progress)
* **Frontend:** HTML5, Vanilla CSS3 (custom properties, responsive layout), Vanilla JavaScript
* **Workflow:** Shopify CLI (`shopify theme dev`), Git & GitHub

---

## ✅ Roadmap
- [x] Set up a dev store in Shopify Partners (branding, collections, products with variants, PLN currency)
- [x] Core theme architecture (`layout/theme.liquid`, `templates/`, `assets/`)
- [x] Custom Product Page (`templates/product.liquid`) with variant handling and Add to Cart flow
- [x] Custom Cart Page (`templates/cart.liquid`) with quantity updates, item removal, and checkout redirect
- [ ] JSON templates & customizable sections with `{% schema %}` (Hero banner, Featured Collection)
- [ ] Dynamic variant image switching & interactive cart drawer (Ajax Cart API) 🛒
- [ ] Polish & English translations (`locales/`) 🌍
- [ ] Mobile performance & Core Web Vitals optimization ⚡

