# AI Automation & Full-Stack E-Commerce Portfolio

A curated engineering portfolio showcasing production **n8n AI automation pipelines** and **Flutter mobile e-commerce applications** built for real-world retail and online businesses.

---

## 1. Self-Hosted AI & Business Process Automation (`01-n8n-automation/`)

End-to-end automated workflows running on self-hosted `n8n` to eliminate repetitive marketing and catalog operations:

* **Workflow JSON Blueprint:** [`01-n8n-automation/zngbd-products-autoupdate-workflow.json`](01-n8n-automation/zngbd-products-autoupdate-workflow.json) — Sanitized n8n workflow featuring API fetching, Google Sheets sync, custom JavaScript change detection (`Compare Code`), and conditional updates (`Has Changes?`).

### Production n8n Instance Overview
![n8n Dashboard Overview](01-n8n-automation/n8n-dashboard-overview.png)

### SAFA Doors — Google Business Profile Auto-Poster
![SAFA Doors GBP Auto Post](01-n8n-automation/safa-doors-gbp-auto-post.png)

### ZNGBD — Facebook Social Media Auto-Poster
![ZNGBD Facebook Auto Poster](01-n8n-automation/zngbd-facebook-auto-poster.png)

### ZNGBD — Product Catalog Auto-Update Workflow
![ZNGBD Products Auto Update](01-n8n-automation/zngbd-products-autoupdate-workflow.png)

---

## 2. Mobile E-Commerce Applications (`02-flutter-ecommerce-apps/`)

Cross-platform mobile shopping experiences built for **ZNGBD** and **SAFA Doors & Furniture**, featuring localized checkout flows and payment gateway integrations:

### ZNGBD Storefront & Catalog
| All Products Preview | New Collection Showcase |
| :---: | :---: |
| ![ZNGBD All Products](02-flutter-ecommerce-apps/zngbd-all-products-preview.jpeg) | ![ZNGBD New Collection](02-flutter-ecommerce-apps/zngbd-new-collection-drones.jpg) |

### ZNGBD Localized Checkout & OTP Flow
| Shipping & OTP Verification | Delivery & COD Summary |
| :---: | :---: |
| ![ZNGBD Checkout OTP](02-flutter-ecommerce-apps/zngbd-checkout-shipping-otp.jpeg) | ![ZNGBD Delivery Summary](02-flutter-ecommerce-apps/zngbd-checkout-delivery-summary.jpeg) |

### SAFA Doors & Furniture App
| Home Showcase | Product Details | SSLCommerz & Bank Checkout |
| :---: | :---: | :---: |
| ![SAFA Door Home](02-flutter-ecommerce-apps/safa-door-home-showcase.jpeg) | ![SAFA Door Details](02-flutter-ecommerce-apps/safa-door-product-details.jpeg) | ![SAFA Door Checkout](02-flutter-ecommerce-apps/safa-door-checkout-payment.jpeg) |

---

## Tech Stack & Tools
* **Automation & AI:** n8n (Self-Hosted), Google Gemini API, Facebook Graph API, Google Business Profile API, Webhooks
* **Mobile & Web:** Flutter, Dart, WooCommerce / REST APIs, SSLCommerz Payment Gateway
* **Infrastructure & DevOps:** Linux, Docker, Cloudflare Tunnels, Git/GitHub
