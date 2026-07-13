# Site vitrine — Abrasive Design

Site statique (HTML/CSS/JS pur, zéro framework) pour **Abrasive Design**, atelier de
menuiserie & ébénisterie sur mesure à Évry-Courcouronnes. Objectif : générer des
demandes de devis. Prévu pour **GitHub Pages**.

## Structure

```
site/
├── index.html            Accueil (hero, prestations, démarche, CTA)
├── realisations.html     Galerie de réalisations (placeholders bois à remplacer)
├── savoir-faire.html     Atelier, démarche, matériaux, équipe
├── contact.html          Formulaire de devis + coordonnées + carte
├── mentions-legales.html
├── confidentialite.html  (RGPD)
├── css/style.css         Design system complet (tokens, composants)
├── js/main.js            Menu mobile, reveal au scroll, compteurs, envoi du formulaire
├── assets/favicon.svg
├── robots.txt
├── sitemap.xml
└── .nojekyll             (évite le traitement Jekyll sur GitHub Pages)
```

---

## 1. Brancher le formulaire de devis (OBLIGATOIRE pour recevoir les leads)

Le formulaire utilise **Web3Forms** (gratuit, compatible site statique, aucune donnée
revendue). Sans clé, le formulaire affiche un message invitant à téléphoner.

1. Aller sur **https://web3forms.com** → saisir l'e-mail qui doit **recevoir les
   demandes** → récupérer la **Access Key** (gratuite, illimitée).
2. Dans `contact.html`, remplacer :
   ```html
   <input type="hidden" name="access_key" value="WEB3FORMS_ACCESS_KEY">
   ```
   par votre clé :
   ```html
   <input type="hidden" name="access_key" value="a1b2c3d4-....">
   ```
3. C'est tout. Les demandes arrivent par e-mail. (Le script `js/main.js` gère l'envoi,
   le message de succès/erreur et un anti-spam honeypot.)

### Variante Formspree (si vous préférez)
Créer un formulaire sur **https://formspree.io**, récupérer l'URL `https://formspree.io/f/xxxx`,
puis dans `contact.html` : supprimer le champ `access_key`, ajouter `action="https://formspree.io/f/xxxx" method="POST"`
sur la balise `<form>`, et retirer l'`id="devis-form"` (ou adapter le JS). Web3Forms
reste l'option la plus simple ici.

---

## 2. Remplacer les placeholders photos

Aucune vraie photo n'est utilisée pour l'instant (règle : pas de fausse réalisation).
Les zones marquées **« Photo à venir »** / **« Photo à fournir »** sont des textures bois
générées. À remplacer par les vraies photos HD de M. Lucas :

- **Hero (accueil)** : bloc `.hero-visual` dans `index.html`. Remplacer le `<div>` par
  une `<img src="assets/hero.jpg" alt="…">` (ou un `background-image` dans le CSS).
- **Galerie** (`realisations.html`) : chaque `.gph …` est un placeholder. Remplacer par
  `<img src="assets/realisation-1.jpg" alt="Buffet en noyer sur mesure" loading="lazy">`.
- **Atelier / équipe** (`savoir-faire.html`) : blocs `.split-visual`.

**Conseils photos** : format paysage ou portrait net, ≥ 1600 px de large, compressées
(TinyPNG/Squoosh) pour la vitesse. Garder un `alt` descriptif pour le SEO et l'accessibilité.

---

## 3. Déploiement GitHub Pages — ✅ FAIT

- Repo : **https://github.com/SprintAlex/abrasive-design-site** (public)
- Preview en ligne : **https://sprintalex.github.io/abrasive-design-site/**
- Les URL `canonical`/`og:url`/`sitemap`/`robots` sont déjà réglées sur cette adresse.
- Le preview est en **`noindex`** (pages principales) pour ne pas polluer Google avec
  une URL temporaire. À repasser en `index, follow` lors du passage au vrai domaine.

Pour redéployer après une modif : `git add -A && git commit -m "..." && git push`
(la branche `main` se reconstruit toute seule en ~1 min).

> ⚠️ Tant que le client n'a pas payé/validé, on reste sur le sous-domaine `github.io`.
> Ne pas brancher le domaine final du client avant accord.

---

## 4. Passer sur un domaine personnalisé (plus tard)

1. Acheter le domaine (ex. `abrasive-design.fr`).
2. Repo → **Settings → Pages → Custom domain** → saisir le domaine → **Save**.
   Un fichier `CNAME` est créé automatiquement.
3. Chez le registrar (DNS) : ajouter un `CNAME` `www` → `<utilisateur>.github.io`, et les
   4 enregistrements `A` de GitHub Pages pour l'apex (`185.199.108-111.153`).
4. Cocher **Enforce HTTPS**.
5. **Remplacer partout** l'URL actuelle `https://sprintalex.github.io/abrasive-design-site`
   par le vrai domaine dans : `<link rel="canonical">` et `og:url` de chaque page HTML,
   `robots.txt`, `sitemap.xml` et le bloc `schema.org` de `index.html`. (Recherche/remplacement global.)
6. **Repasser les pages principales en `index, follow`** (elles sont en `noindex` pour le preview) :
   `index.html`, `realisations.html`, `savoir-faire.html`, `contact.html`.

---

## 5. À faire / à vérifier avant mise en ligne définitive

- [ ] Coller la clé Web3Forms (section 1) — **sinon aucun lead ne remonte**.
- [ ] Remplacer les **placeholders photos** par les vraies photos de M. Lucas (gallery = ses réalisations réelles, pas d'images IA sur le site de prod).
- [ ] Au passage domaine : swap URL github.io → vrai domaine + `noindex`→`index` (section 4).
- [ ] Vérifier le **code postal** : brief = `91000`, mais Google Maps résout l'adresse en **`91080`** → à confirmer avec le client.
- [ ] Compléter les **mentions légales** (SIREN/SIRET, capital, RCS, TVA, e-mail).
- [ ] Renseigner les **horaires** réels (placeholder « à confirmer » sur la page contact + schema).
- [ ] Vérifier les **coordonnées GPS** du schema (`latitude`/`longitude` dans `index.html`).
- [ ] Ajouter une image `assets/og-cover.jpg` (partage réseaux sociaux, 1200×630).
