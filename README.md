# IA au Quotidien — pages légales

Site statique public (français) de l'application Meta/Facebook **IA au Quotidien** : actualités, innovations
et informations sur l'intelligence artificielle, publiées sur la Page Facebook du même nom.

Hébergé avec GitHub Pages depuis la branche `main`, dossier `/ (root)`.

## Pages

| Page | URL |
|---|---|
| Accueil | https://mahadouch.github.io/ia-au-quotidien/ |
| Politique de confidentialité | https://mahadouch.github.io/ia-au-quotidien/privacy-policy/ |
| Suppression des données utilisateur | https://mahadouch.github.io/ia-au-quotidien/data-deletion/ |

## Arborescence

```text
ia-au-quotidien/
├── index.html
├── privacy-policy/
│   └── index.html
├── data-deletion/
│   └── index.html
└── README.md
```

## Caractéristiques techniques

- HTML5 + CSS3 uniquement, aucune dépendance, aucun framework, aucune ressource externe (pas de police
  distante, pas de CDN, pas de script tiers).
- Responsive : mise en page fluide de 320 px à grand écran.
- Aucun cookie, aucun outil de mesure d'audience, aucun traceur.
- Liens internes relatifs, donc valables aussi en ouverture locale des fichiers.
- Aucune clé, aucun jeton, aucun secret Meta n'est présent dans ce dépôt.

## Contact

news.ai.influencer@gmail.com

## Mise à jour du contenu

Modifier le HTML concerné, puis :

```bash
git add .
git commit -m "docs: mise à jour des pages légales"
git push origin main
```

GitHub Pages republie automatiquement en une à deux minutes.
