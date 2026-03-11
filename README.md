# Déployer sur Vercel

Ce projet est un site statique (HTML + assets).

## Option 1 — via le site Vercel (recommandé)

1. Pousse le projet sur GitHub (ou GitLab/Bitbucket).
2. Sur Vercel : **New Project** → **Import** ton repo.
3. Framework : **Other** (ou “No framework detected”).
4. Build Command : **None**.
5. Output Directory : **.** (la racine).
6. Deploy.

`vercel.json` redirige automatiquement `/` vers `anniversaire-nadjat.html`.

## Option 2 — via la CLI Vercel

```bash
npm i -g vercel
vercel
vercel --prod
```

