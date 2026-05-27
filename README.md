# mike-introduction
presentation github


# Michael Banicles — Fullstack Developer

**Astro · React · TypeScript · Supabase · Cloudflare · PostgreSQL**

Je build des applications web production-ready : architecture multi-tenant,
sécurité base de données, déploiement edge. Disponible pour missions freelance.

📍 Paris, France · 📬 [LinkedIn]([https://linkedin.com/in/](https://www.linkedin.com/in/michael-richard-banicles/))

---

## Stack

**Frontend** — Astro 5, React, TypeScript, Tailwind CSS v4, daisyUI  
**Backend** — Supabase (Postgres + RLS + Edge Functions), PHP, Python  
**Infra & Deploy** — Cloudflare Pages/Workers, VPS, GitHub Actions  
**Paiement** — Stripe Checkout, Webhooks, idempotence  

---

## Projet phare — Écosystème VTC HUB

Deux applications interconnectées sur la même base Supabase multi-tenant.

---

### 🚖 VTC HUB — ERP SaaS (Backoffice chauffeur)

Application de gestion complète pour chauffeurs VTC indépendants.

**Ce que j'ai construit :**
- Architecture multi-tenant avec isolation stricte par Row Level Security (RLS)
- Booking engine avec Stripe Checkout + gestion des remboursements partiels
- Transactions SQL atomiques (PL/pgSQL) pour l'intégrité des données critiques
- Audit trail immuable sur tous les mouvements financiers
- Reporting mensuel/annuel via vues SQL avec isolation par tenant
- Deploy sur Cloudflare Pages avec SSR Astro

**Stack :** Astro · TypeScript · Supabase · PostgreSQL · PL/pgSQL · Stripe · Cloudflare

[→ Voir le repo](https://github.com/mike-banner/VTC_MVP)

---

### 🌐 VTC DRIVERS — Vitrine client multi-tenant

Site de réservation "Shopify-like" : chaque chauffeur a son propre domaine
personnalisé servi depuis une seule base de code.

**Ce que j'ai construit :**
- Résolution du tenant à la volée par host-header (CNAME personnalisé par chauffeur)
- Tunnel de réservation React avec calcul de prix côté Edge Function (0 exposition client)
- SEO local prédictif : landing pages par ville + Schema.org LocalBusiness/TaxiService
- Lighthouse > 90 : optimisation images Astro 5, gestion asynchrone tiers
- Architecture documentée : ADR, RULES.md, BUSINESS_FLOWS.md, SUPABASE.md

**Stack :** Astro 5 · React · TypeScript · Tailwind v4 · Supabase · Stripe · daisyUI

[→ Voir le repo](https://github.com/mike-banner/VTC_DRIVERS)

---

## Ce que je fais

- Applications SaaS avec auth, multi-tenant, paiement
- Architecture base de données sécurisée (RLS, triggers, contraintes SQL)
- Intégrations API tierces (Stripe, webhooks, Edge Functions)
- Deploy & infra Cloudflare (Pages, Workers, DNS)
- SEO technique (Schema.org, OpenGraph, performance Lighthouse)

---

## Disponibilité

✅ Disponible pour missions freelance / remote  
💬 Réponse sous 24h
