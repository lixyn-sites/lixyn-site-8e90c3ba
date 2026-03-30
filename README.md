# @lixyn/site-template

Template **Astro** statique : **source de vérité** du dépôt GitHub **`lixyn-sites/site-template`** (ce dépôt). Le mono-repo **Lixyn** l’embarque sous `apps/site-template` en **sous-module** — modifier le template **ici**, puis mettre à jour le pointeur de sous-module côté Lixyn.

Base pour les sites générés (un **dépôt GitHub par site** client, hors mono-repo plateforme).

## Build

À la racine du mono-repo :

```bash
pnpm --filter @lixyn/site-template build
```

Sortie : `dist/`. Même commande que la CI des dépôts site ([`.github/workflows/ci.yml`](.github/workflows/ci.yml)) et que Cloudflare Pages ([`docs/cloudflare-pages-site.md`](../../docs/cloudflare-pages-site.md)).

## Skills (variabilité métier)

Le contrat côté template est le fichier **`src/generated/skills.json`** : liste d’objets avec au minimum `id`, `title`, `description`, `content_md` (Markdown). Les **workers / pipeline** produisent ou fusionnent ce fichier avant le build ; au MVP il peut être versionné à la main pour les essais.

- **Sélection au build** : variable d’environnement optionnelle `PUBLIC_LIXYN_SKILL_ID` (voir `.env.example`). Si absente ou ID inconnu, le skill `id === "default"` est utilisé, sinon le premier de la liste.
- **Rendu** : la page d’accueil interprète le Markdown de `content_md` via `marked`.

> **Note :** `skills-lock.json` à la racine du package référence des *agent skills* (outillage Claude / Astro) ; ce n’est pas le fichier métier consommé par les pages du site. Le fichier métier pour le site est **`src/generated/skills.json`**.

## Cloudflare Pages — c’est **ici** que ça part

Ce package est la **racine du site** : tout ce qui est poussé sur **Cloudflare Pages** est le dossier **`dist/`** produit par le build **dans ce répertoire** (`apps/site-template` dans le mono-repo).

1. Depuis la racine du mono-repo : `pnpm install` puis `pnpm --filter @lixyn/site-template build` → `apps/site-template/dist/`.
2. Déploiement Wrangler **depuis ce dossier** (variables `CLOUDFLARE_ACCOUNT_ID`, `CLOUDFLARE_API_TOKEN`) :

   ```bash
   cd apps/site-template
   pnpm run deploy:pages -- --project-name=lixyn-site-<slug-8-hex>
   ```

   (`wrangler.toml` est à la racine de ce package ; le script `deploy:pages` exécute `wrangler pages deploy dist`.)

### CI sur **chaque dépôt site** (`lixyn-site-{slug}`)

Ce template embarque [`.github/workflows/ci.yml`](.github/workflows/ci.yml) (build sur push/PR) et [`.github/workflows/pages-deploy.yml`](.github/workflows/pages-deploy.yml) (déploiement Wrangler). Le worker et tout clone du template les **copient** : la pipeline tourne sur **chaque dépôt de l’org** sauf le dépôt source **`site-template`** (exclu par condition sur le nom du repo — ce dépôt ne build / ne déploie pas via ces workflows).

Le dépôt **`lixyn-sites/site-template`** sert uniquement de source de vérité ; le mono-repo **Lixyn** n’a pas de workflow dédié au template (validation locale : `pnpm --filter @lixyn/site-template build`, ou CI sur un dépôt `lixyn-site-*` après mise à jour du sous-module).

- **Build** : à chaque push sur `main` / `master` (et PRs), sauf sur le dépôt nommé **`site-template`** (exclu).
- **Pages** : `workflow_dispatch`, ou push sur `main` si les secrets **`CLOUDFLARE_ACCOUNT_ID`** et **`CLOUDFLARE_API_TOKEN`** sont définis sur ce dépôt ; le nom du projet Pages par défaut est le **nom du dépôt** (ex. `lixyn-site-a1b2c3d4`). Optionnel : secret `CF_PAGES_PROJECT_NAME`.

Mise à jour des URLs côté API Lixyn : **`POST /companies/{id}/pages/sync-from-cloudflare`** (voir [`docs/cloudflare-pages-site.md`](../../docs/cloudflare-pages-site.md)).

## Déploiement & dépôts site

- Détail plateforme : [`docs/cloudflare-pages-site.md`](../../docs/cloudflare-pages-site.md)
- Convention de nommage et création d’un dépôt exemple : [`docs/github-site-repos.md`](../../docs/github-site-repos.md)
