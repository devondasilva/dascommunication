# DAS COM — plateforme de l'agence

Site, portfolio, espace client et dashboard de **DAS Communication** : marketing digital, design graphique, SEO, sites et applications, communication événementielle.

![Accueil](docs/captures/accueil.webp)

## Phase 1 : fondations (cette branche)

| Livré | Détail |
| --- | --- |
| **Nouveau design** | Typographie DM Serif Text (titres) + Raleway (texte), indigo et teal du logo, mur d'affiches animé en ouverture, réalisations en mosaïque |
| **Services qui donnent envie de cliquer** | Cartes rectangulaires aux angles discrets, prix en grand, livrables, délai, badge « Le plus demandé » calculé sur les vraies commandes, boutons « Commander » et « Détails » ; bannière d'appel au devis |
| **Base PostgreSQL** | Drizzle ORM, migrations versionnées. Sans configuration : PostgreSQL embarqué (PGlite) en mode démo |
| **Connexion Google** | Pour les clients (Auth.js v5). Le compte est créé à la première connexion |
| **Comptes équipe** | E-mail + mot de passe (scrypt), **double authentification** TOTP, blocage après 5 échecs |
| **Rôles et permissions** | 9 rôles par défaut (super-admin, chef de projet, commercial, comptable, designer, community manager, développeur, expert SEO, rédacteur) + rôles personnalisés ; 12 permissions vérifiées côté serveur |
| **Recrutement** | Invitation d'un membre par lien sécurisé (7 jours), choix du rôle et des compétences, désactivation |
| **Espace client** | Profil à compléter, liste des projets, devis pré-rempli, suivi de commande |
| **Dashboard** | Menu adapté au rôle, montants masqués sans accès finances, pages Équipe, Rôles, Clients, Journal d'audit, Mon compte |
| **Réalisations (portfolio)** | Ajout de projets par catégorie (logos, web, visuels, édition) depuis le dashboard : glisser-déposer de plusieurs visuels, redimensionnement automatique en WebP, couverture, ordre, textes alternatifs, publication et mise en avant sur l'accueil |
| **Tarifs** | Prix de départ et délais de tous les services sur un seul écran, enregistrement groupé, historique dans le journal |
| **Paramètres du site** | E-mail, téléphone, WhatsApp, réseaux sociaux, textes de la bannière devis : modifiables sans toucher au code |
| **Français et anglais** | Tout le site public, l'espace client et le suivi de commande en anglais sous `/en` (`/en/services`…), sélecteur de langue, balises hreflang et sitemap bilingue. Textes anglais des services, réalisations et bannière saisis dans le dashboard (le français s'affiche si l'anglais est vide) |
| **Prix en dollars** | Le visiteur choisit F CFA ou dollars (dollars par défaut en anglais). Prix en dollars saisis dans Tarifs, ou convertis automatiquement au taux des Paramètres. Chaque commande garde sa devise et sa langue : l'équipe facture et répond dans les bonnes |
| **Sécurité** | Journal d'audit, en-têtes HTTP de sécurité, jetons d'invitation hachés, redirections contrôlées |

<table>
<tr><td><img src="docs/captures/services.webp" alt="Cartes de services"></td><td><img src="docs/captures/banniere.webp" alt="Bannière devis"></td></tr>
<tr><td><img src="docs/captures/dashboard.webp" alt="Dashboard"></td><td><img src="docs/captures/connexion.webp" alt="Connexion"></td></tr>
<tr><td><img src="docs/captures/roles.webp" alt="Matrice des rôles"></td><td><img src="docs/captures/espace-client.webp" alt="Espace client"></td></tr>
</table>

## Démarrer en local (2 minutes, sans rien configurer)

```bash
npm install
npm run dev
```

Ouvrez http://localhost:3000. Sans `DATABASE_URL`, le **mode démo** s'active : la base est créée dans `.pglite/` avec des données fictives.

| Compte de test | Accès |
| --- | --- |
| `admin@demo.dascom` / `DasCom-demo-2026` | Super-administrateur |
| `designer@demo.dascom` / `Designer-demo-2026` | Designer : commandes et modifications uniquement |
| Bouton « Visiter l'espace client de démonstration » | Espace client (sans Google) |

## Mettre en production (Vercel)

1. **Base de données** : dans le projet Vercel → Storage → *Neon Postgres* (gratuit). `DATABASE_URL` est ajouté automatiquement.
2. **Variables** (Settings → Environment Variables), voir `.env.example` :
   - `AUTH_SECRET` : `npx auth secret`
   - `ADMIN_EMAIL` et `ADMIN_PASSWORD` : votre compte super-administrateur
   - `AUTH_GOOGLE_ID` et `AUTH_GOOGLE_SECRET` : identifiants OAuth Google
   - `NEXT_PUBLIC_SITE_URL` : l'adresse publique du site
   - `BLOB_READ_WRITE_TOKEN` : ajouté automatiquement en créant un store **Blob** (Storage → Blob). Indispensable pour que les visuels envoyés depuis le dashboard soient conservés
3. **Google** : dans Google Cloud Console, créez un *ID client OAuth* (application Web) avec l'URI de redirection `https://VOTRE-DOMAINE/api/auth/callback/google`.
4. Déployez. Le script `vercel-build` applique les migrations et crée le super-administrateur avant le build.

> Sans `DATABASE_URL`, un déploiement Vercel fonctionne aussi, en **mode démo** : pratique pour prévisualiser, mais les données sont temporaires et propres à chaque instance.

## Langues et devises

- **Adresses** : français à la racine (`/services`), anglais sous `/en` (`/en/services`). Le fichier `src/proxy.ts` retire le préfixe et transmet la langue ; une seule arborescence de pages sert les deux langues. Le dashboard reste en français.
- **Textes de l'interface** : écrits côte à côte dans le code, `tr("Demander un devis", "Get a quote")` (outils dans `src/i18n/`).
- **Contenus** : champs « Version anglaise » des formulaires Services et Réalisations, colonnes anglaises de la bannière dans Paramètres. Les listes du dashboard signalent ce qui reste à traduire.
- **Dollars** : colonne « Prix ($ US) » dans Tarifs ; vide = conversion au taux de Paramètres → Prix en dollars (600 F CFA pour 1 $ par défaut), arrondie. Le chiffre d'affaires du tableau de bord additionne tout en F CFA à ce taux.

## Stockage des visuels

Les images envoyées depuis **Dashboard → Réalisations** sont compressées dans le navigateur, puis redimensionnées (1600 px, WebP) côté serveur.

- Avec `BLOB_READ_WRITE_TOKEN` : stockage **Vercel Blob**, permanent.
- Sans : dossier local `.fichiers/` (parfait en développement). Sur Vercel, ce dossier est temporaire : le dashboard affiche une alerte tant que Blob n'est pas configuré.

## Scripts

| Commande | Effet |
| --- | --- |
| `npm run dev` | Développement |
| `npm run build` / `npm start` | Production |
| `npm run lint` / `npm run typecheck` | Vérifications |
| `npm run db:generate` | Génère une migration après modification de `src/db/schema.ts` |
| `npm run db:setup` | Applique les migrations et les données initiales sur `DATABASE_URL` (`-- --demo` pour ajouter les données fictives) |

## Structure

```
src/
├── auth.ts, auth.config.ts   Auth.js : Google, équipe (mot de passe + 2FA), démo
├── proxy.ts                  Redirections rapides (dashboard, espace, connexion)
├── actions/                  Server Actions : public, auth, compte, équipe, admin
├── app/
│   ├── (site)/               Site public, devis, suivi, réalisations
│   ├── connexion/            Connexion client / équipe
│   ├── invitation/[jeton]/   Activation d'un compte équipe
│   ├── espace/               Espace client
│   ├── fichiers/[nom]/       Visuels stockés localement
│   └── dashboard/            Back-office (réalisations, tarifs, paramètres, équipe, rôles…)
├── db/                       Schéma, migrations embarquées, données initiales (dont le portfolio d'origine)
└── lib/                      Permissions, sessions, 2FA, audit, stockage, paramètres
```

## Phases suivantes

2. **Packages par type d'événement** (mariage, lancement, séminaire…) regroupant des réalisations, blog
3. **Devis** PDF signés en ligne, livrables, révisions
4. **Paiements** Mobile Money (FedaPay / KkiaPay) et carte (Stripe), factures
5. **Eury** (assistante IA), chat en direct, notifications e-mail / WhatsApp
6. Avis clients, recrutement avancé (offres, candidatures), affectation des projets aux membres
7. Tests de bout en bout automatisés, performance, documentation
