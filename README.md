# 🛍️ Naoko Marty – My Custom Shopify Theme

 This is my custom Shopify theme built from scratch using **Liquid, JSON templates, `{% schema %}` sections**, and **Shopify CLI**. I'm building a fashion store inspired by the Polish brand NAOKO (which I genuinely love! ❤️) to really understand how Shopify themes work under the hood.

> 🚧 **Status:** Work in Progress – actively coding and learning!

---

## 🛠️ What I'm using
* **Shopify (Online Store 2.0):** Liquid, JSON templates, `{% schema %}`, Section Groups, Locales (`PL` / `EN`)
* **Frontend:** HTML5, CSS3 (mobile-first RWD 📱), Vanilla JavaScript
* **Workflow:** Shopify CLI (dev theme), Git & GitHub (branches, commits, Pull Requests)

## ✅ Roadmap
- [x] Set up a dev store in Shopify Partners (logo, collection, products with variants)
- [x] Basic theme folder structure (`layout/theme.liquid`, `templates/`, `config/`)
- [ ] JSON templates & custom sections with `{% schema %}` (Hero banner, Featured Collection)
- [ ] Variant switching & interactive cart drawer (Ajax Cart API) 🛒
- [ ] Polish & English translations (`locales/`) 🌍
- [ ] Mobile speed & Core Web Vitals checks ⚡

## 🚀 Running it locally
If you have **Shopify CLI** installed and a dev store ready:

```bash
shopify theme dev --store=your-store.myshopify.com