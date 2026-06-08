# BOOST ACTIVITY — BLUEPRINT TECHNIQUE

## Date: 9 avril 2026
## Statut: A VALIDER PAR ADEL

---

## 1. ARCHITECTURE GLOBALE

```
boostactivity.fr          →  Vitrine publique (vendre)
app.boostactivity.fr      →  Dashboard client (utiliser)
api.boostactivity.fr      →  Backend API (tout gerer)
```

### Vitrine (boostactivity.fr)
- React + Vite + Tailwind + TypeScript (meme stack qu'aujourd'hui)
- Deploye sur Vercel (auto-deploy, gratuit, rapide)
- REFONTE COMPLETE du contenu — nouveau positionnement plateforme
- Pages metiers dynamiques
- Formulaire contact → Formspree (deja en place)
- Paiement → Stripe Checkout (lien de paiement unique)

### Dashboard client (app.boostactivity.fr)
- React + Vite + Tailwind + TypeScript
- Deploye sur Vercel (sous-domaine app.)
- Auth: email + mot de passe (bcrypt + JWT)
- Mobile-first (les clients sont sur telephone)
- Connexion a l'API backend

### Backend API (api.boostactivity.fr)
- Express.js (meme stack que le backend Jarvis)
- Heberge sur le serveur Contabo (161.97.122.74)
- Base de donnees: SQLite (better-sqlite3) pour commencer, migration PostgreSQL si besoin
- Port: 4040
- Nginx reverse proxy avec SSL (Let's Encrypt)
- Authentification: JWT
- Paiement: Stripe API
- Cron jobs: APScheduler ou node-cron pour les taches recurrentes

---

## 2. BASE DE DONNEES

### Tables

```sql
-- Clients
clients {
  id            INTEGER PRIMARY KEY
  email         TEXT UNIQUE NOT NULL
  password_hash TEXT NOT NULL
  first_name    TEXT NOT NULL
  last_name     TEXT NOT NULL
  phone         TEXT
  business_name TEXT NOT NULL
  business_type TEXT NOT NULL          -- "restaurant", "coiffeur", "plombier", etc.
  business_address TEXT
  business_city TEXT
  business_zip  TEXT
  offer         TEXT NOT NULL          -- "essentiel", "pro", "complet"
  access_until  DATE                   -- date d'expiration de l'acces
  site_url      TEXT                   -- URL du site cree pour le client
  google_place_id TEXT                 -- pour les avis Google
  instagram_id  TEXT
  facebook_page_id TEXT
  created_at    DATETIME DEFAULT CURRENT_TIMESTAMP
  status        TEXT DEFAULT 'active'  -- active, expired, cancelled
}

-- Outils actives par client
client_tools {
  id            INTEGER PRIMARY KEY
  client_id     INTEGER REFERENCES clients(id)
  tool_slug     TEXT NOT NULL          -- "rdv", "devis", "menu", "catalogue", "fidelite", etc.
  activated_at  DATETIME DEFAULT CURRENT_TIMESTAMP
  config        TEXT                   -- JSON config specifique a l'outil
  status        TEXT DEFAULT 'active'
}

-- Paiements
payments {
  id            INTEGER PRIMARY KEY
  client_id     INTEGER REFERENCES clients(id)
  amount        INTEGER NOT NULL       -- en centimes (7900 = 79 EUR)
  offer         TEXT NOT NULL
  stripe_payment_id TEXT
  paid_at       DATETIME
  period_start  DATE
  period_end    DATE
  status        TEXT DEFAULT 'pending' -- pending, paid, failed, refunded
}

-- Publications reseaux sociaux
social_posts {
  id            INTEGER PRIMARY KEY
  client_id     INTEGER REFERENCES clients(id)
  platform      TEXT NOT NULL          -- "instagram", "facebook"
  content       TEXT NOT NULL
  image_url     TEXT
  scheduled_at  DATETIME
  published_at  DATETIME
  status        TEXT DEFAULT 'draft'   -- draft, scheduled, published, failed
  client_approved INTEGER DEFAULT 0
}

-- Avis Google
reviews {
  id            INTEGER PRIMARY KEY
  client_id     INTEGER REFERENCES clients(id)
  google_review_id TEXT
  author        TEXT
  rating        INTEGER
  text          TEXT
  suggested_reply TEXT                 -- reponse suggeree par Jarvis
  actual_reply  TEXT                   -- reponse publiee
  replied_at    DATETIME
  fetched_at    DATETIME DEFAULT CURRENT_TIMESTAMP
}

-- Visuels
visuals {
  id            INTEGER PRIMARY KEY
  client_id     INTEGER REFERENCES clients(id)
  type          TEXT                   -- "promo", "post", "banner", "flyer"
  description   TEXT                   -- ce que le client a demande
  image_url     TEXT                   -- URL du visuel genere
  created_at    DATETIME DEFAULT CURRENT_TIMESTAMP
  status        TEXT DEFAULT 'pending' -- pending, done, delivered
}

-- Demandes de modification site
site_requests {
  id            INTEGER PRIMARY KEY
  client_id     INTEGER REFERENCES clients(id)
  request       TEXT NOT NULL          -- texte libre du client
  response      TEXT                   -- ce qui a ete fait
  created_at    DATETIME DEFAULT CURRENT_TIMESTAMP
  completed_at  DATETIME
  status        TEXT DEFAULT 'pending' -- pending, in_progress, done
}

-- Stats mensuelles
monthly_stats {
  id            INTEGER PRIMARY KEY
  client_id     INTEGER REFERENCES clients(id)
  month         TEXT NOT NULL          -- "2026-04"
  site_visits   INTEGER DEFAULT 0
  phone_clicks  INTEGER DEFAULT 0
  direction_clicks INTEGER DEFAULT 0
  social_reach  INTEGER DEFAULT 0
  new_reviews   INTEGER DEFAULT 0
  avg_rating    REAL DEFAULT 0
  posts_published INTEGER DEFAULT 0
  visuals_created INTEGER DEFAULT 0
}

-- RDV en ligne
appointments {
  id            INTEGER PRIMARY KEY
  client_id     INTEGER REFERENCES clients(id)
  customer_name TEXT NOT NULL
  customer_phone TEXT
  customer_email TEXT
  service       TEXT                   -- type de prestation
  date          DATE NOT NULL
  time          TEXT NOT NULL
  notes         TEXT
  created_at    DATETIME DEFAULT CURRENT_TIMESTAMP
  status        TEXT DEFAULT 'confirmed' -- confirmed, cancelled, done
}

-- Devis en ligne
quotes {
  id            INTEGER PRIMARY KEY
  client_id     INTEGER REFERENCES clients(id)
  customer_name TEXT NOT NULL
  customer_phone TEXT
  customer_email TEXT
  description   TEXT NOT NULL          -- description du besoin
  photos        TEXT                   -- JSON array d'URLs
  created_at    DATETIME DEFAULT CURRENT_TIMESTAMP
  status        TEXT DEFAULT 'new'     -- new, contacted, quoted, won, lost
}

-- Programme fidelite
loyalty_scans {
  id            INTEGER PRIMARY KEY
  client_id     INTEGER REFERENCES clients(id)
  customer_phone TEXT                  -- identifiant du client final
  scanned_at    DATETIME DEFAULT CURRENT_TIMESTAMP
  reward_given  INTEGER DEFAULT 0
}

-- Menu / carte digitale
menu_items {
  id            INTEGER PRIMARY KEY
  client_id     INTEGER REFERENCES clients(id)
  category      TEXT                   -- "Entrees", "Plats", "Desserts", etc.
  name          TEXT NOT NULL
  description   TEXT
  price         REAL
  image_url     TEXT
  available     INTEGER DEFAULT 1
  sort_order    INTEGER DEFAULT 0
}

-- Catalogue produits
catalog_items {
  id            INTEGER PRIMARY KEY
  client_id     INTEGER REFERENCES clients(id)
  category      TEXT
  name          TEXT NOT NULL
  description   TEXT
  price         REAL
  image_url     TEXT
  available     INTEGER DEFAULT 1
  sort_order    INTEGER DEFAULT 0
}
```

---

## 3. API — ENDPOINTS

### Auth
```
POST   /auth/register          -- inscription client (apres validation par nous)
POST   /auth/login             -- connexion → JWT
POST   /auth/forgot-password   -- reset password
GET    /auth/me                -- profil client connecte
```

### Dashboard
```
GET    /dashboard              -- resume: stats du mois, outils actifs, acces restant
GET    /dashboard/stats        -- stats detaillees (visites, clics, avis, posts)
```

### Paiement
```
POST   /payments/checkout      -- cree une session Stripe Checkout → retourne l'URL
GET    /payments/history       -- historique des paiements
POST   /payments/webhook       -- webhook Stripe (confirme le paiement, prolonge l'acces)
```

### Outils
```
GET    /tools                  -- liste des outils + status (actif/inactif) pour ce client
POST   /tools/:slug/activate   -- activer un outil
POST   /tools/:slug/deactivate -- desactiver un outil
```

### Site
```
GET    /site                   -- infos du site du client (URL, pages, derniere modif)
POST   /site/request           -- demander une modification (texte libre)
GET    /site/requests          -- historique des demandes
```

### Reseaux sociaux
```
GET    /social/posts           -- posts planifies + publies
POST   /social/posts/:id/approve  -- approuver un post
POST   /social/posts/:id/edit     -- modifier un post avant publication
```

### Avis Google
```
GET    /reviews                -- liste des avis + reponses suggerees
POST   /reviews/:id/reply      -- publier la reponse (ou modifier avant)
GET    /reviews/qrcode         -- generer le QR code avis
```

### Visuels
```
GET    /visuals                -- bibliotheque de visuels du client
POST   /visuals/request        -- demander un nouveau visuel (description texte libre)
```

### RDV en ligne
```
GET    /appointments           -- liste des RDV
POST   /appointments/:id/cancel -- annuler un RDV
POST   /appointments/block     -- bloquer un creneau
GET    /appointments/settings  -- config (horaires, durees, prestations)
```

### Devis
```
GET    /quotes                 -- liste des demandes de devis
POST   /quotes/:id/status      -- changer le statut (contacte, devis envoye, gagne, perdu)
```

### Menu / carte
```
GET    /menu                   -- la carte complete
POST   /menu/request           -- demander une modification ("ajoute le burger a 13 EUR")
```

### Catalogue
```
GET    /catalog                -- les produits
POST   /catalog/request        -- demander une modification
```

### Fidelite
```
GET    /loyalty                -- stats fidelite (nombre de clients, scans, recompenses)
GET    /loyalty/qrcode         -- QR code a imprimer
```

### Public (pas d'auth — pour le site du client)
```
GET    /public/:client_slug/menu        -- carte du restaurant (affichee sur le site client)
GET    /public/:client_slug/catalog     -- catalogue de la boutique
GET    /public/:client_slug/book        -- formulaire RDV
POST   /public/:client_slug/book        -- soumettre un RDV
GET    /public/:client_slug/quote       -- formulaire devis
POST   /public/:client_slug/quote       -- soumettre un devis
GET    /public/:client_slug/loyalty     -- page scan fidelite
```

---

## 4. INTEGRATIONS EXTERNES

### Stripe
- Mode: paiement unique (PAS subscription)
- Stripe Checkout → redirige le client vers la page Stripe
- Webhook → confirme le paiement, prolonge l'acces de 30 jours
- Produits: 3 (Essentiel 4900, Pro 7900, Complet 9900 centimes)

### Google Business Profile API
- Lire les avis Google du client
- Publier les reponses aux avis
- Mettre a jour la fiche (horaires, photos, description)

### Meta Graph API (Instagram + Facebook)
- Publier des posts sur Instagram Business
- Publier sur Facebook Page
- Lire les stats (reach, engagement)

### Google Analytics (pour les sites clients)
- Tracker les visites, clics telephone, clics itineraire
- Recuperer les stats mensuelles via GA4 API

### Formspree (formulaire vitrine)
- Deja en place pour le formulaire de contact
- Garde pour la vitrine, l'API gere le reste

---

## 5. SITES CLIENTS — COMMENT CA MARCHE

Chaque client a un site web. Comment on le cree et le maintient :

### Option A : Sites statiques generes (RECOMMANDE pour le debut)
- Templates par metier (restaurant, coiffeur, plombier, etc.)
- Generes en HTML/CSS statique par Jarvis
- Heberges sur Vercel ou Netlify (gratuit, rapide)
- Domaine: soit sous-domaine (moncommerce.boostactivity.fr) soit domaine du client
- Modification = Jarvis regenere le site et redeploit

### Structure d'un site client
```
/                    -- Accueil (hero, presentation, horaires, carte)
/menu                -- Carte/menu (restaurant) ou Catalogue (boutique)
/galerie             -- Portfolio/realisations
/avis                -- Avis Google integres
/rdv                 -- Prise de RDV en ligne
/devis               -- Formulaire devis
/contact             -- Adresse, tel, formulaire
/fidelite            -- Programme fidelite (QR code)
```

Pas toutes les pages pour tout le monde. Selon le metier et les outils actives.

### Templates par metier
- template-restaurant : hero + carte + avis + horaires + carte Google
- template-coiffeur : hero + galerie + tarifs + RDV + avis
- template-artisan : hero + zone intervention + devis + realisations + avis
- template-boutique : hero + catalogue + avis + horaires
- template-sante : hero + praticiens + RDV + infos pratiques + avis
- template-pro : hero + services + blog + RDV + avis
- template-evenement : hero + galerie + formules + devis + avis
- template-sport : hero + planning + inscription + avis
- template-general : hero + services + avis + contact (par defaut)

---

## 6. CRON JOBS — TACHES AUTOMATIQUES

```
Toutes les heures:
  - Verifier les acces expires → marquer comme expired
  - Fetcher les nouveaux avis Google pour chaque client actif

Tous les jours a 9h:
  - Generer les posts reseaux du jour pour chaque client
  - Generer les reponses suggerees pour les nouveaux avis

Tous les lundis:
  - Compiler les stats de la semaine

Le 1er du mois:
  - Generer le rapport mensuel pour chaque client
  - Envoyer par email/WhatsApp
  - Rappel de renouvellement si acces expire dans < 7 jours

3 jours avant expiration:
  - Email/SMS de rappel : "Votre acces expire le [date]. Renouvelez pour continuer."
```

---

## 7. DASHBOARD CLIENT — PAGES

```
/login                    -- Connexion
/                         -- Accueil (resume du mois, outils actifs, renouveler)
/site                     -- Mon site (apercu, demander modif)
/site/requests            -- Historique des demandes de modif
/social                   -- Mes reseaux (posts planifies, publies, approuver)
/reviews                  -- Mes avis (liste, reponses, QR code)
/stats                    -- Mes stats (graphiques simples, mois par mois)
/visuals                  -- Mes visuels (bibliotheque, demander un nouveau)
/appointments             -- Mes RDV (liste, bloquer creneaux)
/quotes                   -- Mes devis (demandes recues, statuts)
/menu                     -- Ma carte (menu actuel, demander modif)
/catalog                  -- Mon catalogue (produits, demander modif)
/loyalty                  -- Fidelite (stats, QR code)
/promos                   -- Mes promos (offres flash, visuels)
/settings                 -- Mon compte (infos, mot de passe, offre)
/renew                    -- Renouveler mon acces (→ Stripe Checkout)
```

---

## 8. VITRINE BOOSTACTIVITY.FR — PAGES

```
/                         -- HomePage (hero, ce que vous obtenez, comment ca marche, outils, exemples, offres, FAQ, CTA)
/metiers                  -- Selecteur de metiers
/metiers/:slug            -- Page metier (restaurant, coiffeur, plombier, etc.) avec outils specifiques et exemple
/offres                   -- Les 3 offres en detail
/outils                   -- Tous les outils presentes
/exemples                 -- Sites exemples par metier
/contact                  -- Formulaire de contact
/faq                      -- Questions frequentes
/blog                     -- Articles SEO (garder les existants + nouveaux orientes metiers)
/blog/:slug               -- Article
/legal                    -- Mentions legales
/privacy                  -- Politique de confidentialite
```

---

## 9. PHASES DE CONSTRUCTION

### PHASE 1 — Vitrine (refonte boostactivity.fr)
**Objectif:** Le prospect arrive, comprend, fait confiance, laisse ses coordonnees.

- [ ] Refonte complete HomePage (nouveau positionnement)
- [ ] Page /offres (3 offres, sans engagement, sans prelevement)
- [ ] Page /outils (tous les outils presentes par categorie)
- [ ] Page /metiers + sous-pages par metier (au moins 6 : restaurant, coiffeur, artisan, sante, boutique, pro)
- [ ] Page /exemples (mockups de sites par metier)
- [ ] Page /faq (nouvelles questions)
- [ ] Page /contact (formulaire simple : nom, commerce, telephone)
- [ ] Header + Footer refaits
- [ ] Responsive mobile impeccable
- [ ] SEO : meta, schema.org, sitemap mis a jour
- [ ] Deploy sur Vercel

### PHASE 2 — Backend API + Auth + Paiement
**Objectif:** Un client peut s'inscrire, payer, avoir un acces.

- [ ] Projet Express.js sur le serveur (/home/jarvis/boost-activity-api/)
- [ ] Base de donnees SQLite (tables clients, payments)
- [ ] Auth (register, login, JWT, forgot password)
- [ ] Integration Stripe Checkout (paiement unique)
- [ ] Webhook Stripe (confirme paiement, prolonge acces)
- [ ] Nginx reverse proxy api.boostactivity.fr → port 4040
- [ ] SSL Let's Encrypt
- [ ] Systemd service

### PHASE 3 — Dashboard client (base)
**Objectif:** Le client se connecte, voit son resume, renouvelle.

- [ ] Projet React app.boostactivity.fr
- [ ] Login / mot de passe oublie
- [ ] Page accueil (resume du mois, acces restant, bouton renouveler)
- [ ] Page /settings (infos compte, changer mot de passe)
- [ ] Page /renew (→ Stripe Checkout)
- [ ] Responsive mobile-first
- [ ] Deploy sur Vercel

### PHASE 4 — Outils essentiels (1 par 1)
**Objectif:** Les outils que 90% des clients utiliseront.

- [ ] Mon Site (apercu + demandes de modification)
- [ ] Mes Stats (visites, clics, appels — graphiques simples)
- [ ] Mes Avis (liste avis Google + reponses suggerees + QR code)
- [ ] Mes Reseaux (posts planifies, approuver, calendrier)
- [ ] Mes Visuels (bibliotheque + demander un nouveau)

### PHASE 5 — Outils specifiques metier
**Objectif:** Les outils qui varient selon le metier.

- [ ] RDV en ligne (coiffeur, beaute, sante)
- [ ] Devis en ligne (artisans)
- [ ] Menu / carte digitale (restaurant)
- [ ] Catalogue produits (boutique)
- [ ] Galerie / portfolio (creatif, artisan)
- [ ] Zone d'intervention (artisans)

### PHASE 6 — Outils avances
**Objectif:** Fidelisation, conversion, croissance.

- [ ] Programme fidelite (QR code, scans, recompenses)
- [ ] Carte cadeau digitale
- [ ] Click & collect
- [ ] Promos / offres flash
- [ ] Blog / contenu
- [ ] Planning / cours

### PHASE 7 — Templates sites clients
**Objectif:** Pouvoir creer un site client en 1h.

- [ ] Template restaurant
- [ ] Template coiffeur/beaute
- [ ] Template artisan
- [ ] Template boutique/commerce
- [ ] Template sante
- [ ] Template pro/service
- [ ] Template evenementiel
- [ ] Template sport
- [ ] Template general
- [ ] Script de generation automatique (nom, adresse, photos → site deploye)

### PHASE 8 — Automatisation Jarvis
**Objectif:** Jarvis gere tout en arriere-plan.

- [ ] Generation automatique des posts reseaux par Jarvis
- [ ] Generation automatique des reponses aux avis
- [ ] Generation automatique des visuels
- [ ] Generation automatique des rapports mensuels
- [ ] Envoi des rappels de renouvellement
- [ ] Monitoring des acces expires

---

## 10. ARBORESCENCE FICHIERS

### Backend (serveur)
```
/home/jarvis/boost-activity-api/
  server.js              -- Point d'entree Express
  package.json
  .env                   -- STRIPE_SECRET_KEY, JWT_SECRET, etc.
  db/
    database.sqlite      -- Base SQLite
    schema.sql           -- Script creation tables
    seed.js              -- Donnees de test
  routes/
    auth.js              -- /auth/*
    dashboard.js         -- /dashboard/*
    payments.js          -- /payments/*
    tools.js             -- /tools/*
    site.js              -- /site/*
    social.js            -- /social/*
    reviews.js           -- /reviews/*
    visuals.js           -- /visuals/*
    appointments.js      -- /appointments/*
    quotes.js            -- /quotes/*
    menu.js              -- /menu/*
    catalog.js           -- /catalog/*
    loyalty.js           -- /loyalty/*
    public.js            -- /public/* (pas d'auth)
  middleware/
    auth.js              -- verification JWT
    access.js            -- verification acces non expire
    rateLimit.js         -- protection anti-abus
  services/
    stripe.js            -- integration Stripe
    google.js            -- Google Business Profile API
    meta.js              -- Meta Graph API (Instagram/Facebook)
    analytics.js         -- Google Analytics API
    jarvis.js            -- interface avec Jarvis (generation contenu)
    email.js             -- envoi emails (rappels, rapports)
  cron/
    scheduler.js         -- tous les cron jobs
    fetchReviews.js      -- recuperer avis Google
    generatePosts.js     -- generer posts reseaux
    generateReports.js   -- rapports mensuels
    checkExpiry.js       -- verifier acces expires
    sendReminders.js     -- rappels renouvellement
```

### Vitrine (local + Vercel)
```
C:\Users\adelm\Documents\Sitewebboostactivitycopie\
  src/
    pages/
      HomePage.tsx           -- REFONTE COMPLETE
      OffresPage.tsx         -- NEW : les 3 offres
      OutilsPage.tsx         -- NEW : tous les outils
      MetiersPage.tsx        -- NEW : selecteur metiers
      MetierDetailPage.tsx   -- NEW : page par metier
      ExemplesPage.tsx       -- NEW : sites exemples
      FAQPage.tsx            -- REFONTE
      ContactPage.tsx        -- REFONTE (formulaire simple)
      BlogPage.tsx           -- GARDER
      BlogPostPage.tsx       -- GARDER
      LegalPage.tsx          -- MISE A JOUR
      PrivacyPage.tsx        -- GARDER
    components/
      Header.tsx             -- REFONTE (nouveau menu)
      Footer.tsx             -- REFONTE
      HeroSection.tsx        -- NEW
      ToolCard.tsx           -- NEW (tuile outil)
      OfferCard.tsx          -- NEW (carte offre)
      MetierCard.tsx         -- NEW (carte metier)
      FAQAccordion.tsx       -- REFONTE
      ContactForm.tsx        -- REFONTE
      SiteExample.tsx        -- NEW (screenshot site exemple)
      StepCard.tsx           -- NEW (etape "comment ca marche")
    data/
      tools.ts               -- NEW : liste des outils avec descriptions
      metiers.ts             -- NEW : liste des metiers avec outils recommandes
      offers.ts              -- NEW : les 3 offres avec details
      faq.ts                 -- REFONTE
      blogPosts.ts           -- GARDER
```

### Dashboard client (nouveau repo)
```
boost-activity-dashboard/
  src/
    pages/
      LoginPage.tsx
      DashboardPage.tsx      -- accueil resume
      SitePage.tsx           -- mon site
      SocialPage.tsx         -- mes reseaux
      ReviewsPage.tsx        -- mes avis
      StatsPage.tsx          -- mes stats
      VisualsPage.tsx        -- mes visuels
      AppointmentsPage.tsx   -- mes RDV
      QuotesPage.tsx         -- mes devis
      MenuPage.tsx           -- ma carte
      CatalogPage.tsx        -- mon catalogue
      LoyaltyPage.tsx        -- fidelite
      PromosPage.tsx         -- mes promos
      SettingsPage.tsx       -- mon compte
      RenewPage.tsx          -- renouveler
    components/
      Sidebar.tsx            -- navigation laterale (desktop)
      BottomNav.tsx          -- navigation bas (mobile)
      ToolTile.tsx           -- tuile outil (actif/inactif)
      StatCard.tsx           -- carte stat
      PostCard.tsx           -- carte post reseau
      ReviewCard.tsx         -- carte avis + reponse
      AppointmentCard.tsx    -- carte RDV
      QuoteCard.tsx          -- carte devis
      RenewBanner.tsx        -- bandeau "votre acces expire dans X jours"
    hooks/
      useAuth.ts             -- gestion JWT
      useApi.ts              -- appels API
      useClient.ts           -- infos client connecte
    utils/
      api.ts                 -- fetch wrapper avec auth
      dates.ts               -- formatage dates
      stripe.ts              -- redirection Stripe Checkout
```

---

## 11. STACK TECHNIQUE RESUME

| Composant | Techno | Hebergement |
|---|---|---|
| Vitrine | React + Vite + Tailwind + TS | Vercel |
| Dashboard | React + Vite + Tailwind + TS | Vercel |
| Backend API | Express.js + SQLite | Contabo (port 4040) |
| Base de donnees | SQLite (better-sqlite3) | Contabo |
| Paiement | Stripe Checkout | — |
| Auth | JWT + bcrypt | — |
| DNS | Vercel (vitrine/dashboard) + Contabo (API) | — |
| SSL | Let's Encrypt (API) + Vercel auto (front) | — |
| Generation contenu | Jarvis (Opus) | Contabo |

---

## 12. VARIABLES D'ENVIRONNEMENT

```env
# Backend (.env)
PORT=4040
JWT_SECRET=...
STRIPE_SECRET_KEY=...
STRIPE_WEBHOOK_SECRET=...
STRIPE_PRICE_ESSENTIEL=price_...
STRIPE_PRICE_PRO=price_...
STRIPE_PRICE_COMPLET=price_...
GOOGLE_API_KEY=...
META_APP_ID=...
META_APP_SECRET=...
FORMSPREE_ID=xeepdoly
DOMAIN=api.boostactivity.fr
FRONTEND_URL=https://app.boostactivity.fr
VITRINE_URL=https://boostactivity.fr
```

---

## 13. SECURITE

- Mots de passe hashes avec bcrypt (12 rounds)
- JWT avec expiration 7 jours
- Rate limiting sur /auth/* (5 req/min)
- Rate limiting global (100 req/min par IP)
- CORS: uniquement boostactivity.fr et app.boostactivity.fr
- Webhook Stripe verifie par signature
- Headers securite (CSP, X-Frame-Options, etc.) via Nginx
- HTTPS partout (Vercel auto + Let's Encrypt API)
- Pas de credentials en dur dans le code

---

## 14. ORDRE DE PRIORITE

```
PHASE 1 → Vitrine             ← C'EST CA D'ABORD
PHASE 2 → Backend + Paiement
PHASE 3 → Dashboard base
PHASE 7 → Templates sites     ← en parallele de Phase 4
PHASE 4 → Outils essentiels
PHASE 5 → Outils metier
PHASE 8 → Automatisation
PHASE 6 → Outils avances
```

La vitrine est la PRIORITE ABSOLUE. Sans elle, rien ne tient. Un prospect doit pouvoir arriver, comprendre, faire confiance, et laisser ses coordonnees. Le reste se construit derriere.
