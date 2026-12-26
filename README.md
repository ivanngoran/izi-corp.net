# izi-corp.net — v2

Site statique (HTML/CSS/JS, aucune dépendance), prêt pour GitHub Pages.

- `index.html` : page d'accueil (hero, services, avant/après, estimateur, méthode, engagements, FAQ, contact)
- `css/site.css` : tous les styles (tokens en tête de fichier)
- `js/site.js` : interactions ; la grille tarifaire de l'estimateur est la constante `GRILLE`
- `mentions-legales.html`, `confidentialite.html`, `404.html`
- `assets/img/` : photos ; `assets/og-izicorp.png` : image de partage (1200×630)
- `CNAME`, `robots.txt`, `sitemap.xml`

Formulaire : IZI Care (`POST https://care.izi-corp.net/api/v1/forms/submit`, `access_key` dans `js/site.js`, honeypot `_honey`).
Suivi d'audience : IZI Care (`izi-analytics.js`, clé du site dans la balise `<script>` de chaque page, sans cookie). Événements nommés par l'attribut `data-izi-event` (boutons WhatsApp, CTA devis, estimateur). Contact : WhatsApp +225 05 01 84 91 91.

Mise en ligne : remplacer le contenu du dépôt `izi-corp.net` par ce dossier, puis pousser sur `main`.
Les anciens fichiers `style.css`, `IDEA.md` et `design/` peuvent être retirés.
