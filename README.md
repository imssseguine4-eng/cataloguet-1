# Le Hub des Prospectus - Blog Statique

## Description

Ceci est un blog statique, responsive et optimisé pour le SEO, construit avec du HTML et du CSS purs. Le blog sert de hub de contenu pour le site principal, [cataloguethisweek.com](https://cataloguethisweek.com/), en fournissant des analyses techniques, des stratégies d'optimisation et des guides détaillés sur les prospectus de supermarchés du monde entier.

Le projet a été conçu pour être léger, rapide et facile à maintenir, sans dépendre de JavaScript ou de frameworks externes. Le thème actuel est **"Tech / Futuristic"** avec un ton de voix **"Tech / Futuristic"**, et le contenu est rédigé en **Français**.

## Caractéristiques

-   **Entièrement Responsive :** Conception "mobile-first" qui s'affiche parfaitement sur tous les appareils.
-   **Thème Tech / Futuriste :** Un design sombre et élégant avec une palette de couleurs bleu marine et des accents bleu néon, la typographie Fira Code et des éléments de design modernes comme des effets de lueur et des bordures nettes.
-   **Optimisé pour le SEO :** Utilise des balises HTML sémantiques (`<article>`, `<nav>`, `<aside>`), une structure de titres appropriée et des balises méta uniques pour chaque page afin de garantir une haute visibilité dans les moteurs de recherche.
-   **HTML et CSS Purs :** Pas de JavaScript, garantissant des temps de chargement ultra-rapides et une maintenance simple.
-   **Images d'Ambiance :** Utilisation d'images de `picsum.photos` pour ajouter un intérêt visuel sans alourdir le projet.
-   **UI Cohérente :** Un en-tête, une mise en page et un pied de page unifiés sur toutes les pages pour une expérience utilisateur professionnelle et cohésive.

## Structure des Fichiers

-   `index.html`: La page principale du blog.
-   `styles.css`: Un seul fichier CSS qui contient tous les styles du site.
-   `offers.html`: Une sous-page qui offre un aperçu des catégories d'offres disponibles sur le site principal.
-   `about.html`: Une sous-page qui détaille la mission du Hub des Prospectus.
-   `contact.html`: Une sous-page avec un formulaire de contact stylisé.
-   `*.html` (ex: `ca-walmart-flyer.html`): Pages d'articles individuels. Chaque page est un fichier HTML autonome.

## Comment Ajouter un Nouvel Article

1.  **Créer un Nouveau Fichier HTML :** Dupliquez un fichier d'article existant (ex: `us-kroger-ad.html`) pour l'utiliser comme modèle. Nommez-le de manière descriptive en utilisant le format `pays-marque-sujet.html`.
2.  **Mettre à Jour les Métadonnées :** Dans la section `<head>`, modifiez le `<title>`, `<meta name="description">` et `<meta name="keywords">` en français pour refléter le contenu du nouvel article.
3.  **Mettre à Jour l'En-tête de l'Article :** Modifiez le titre `<h1>` et le paragraphe `.article-meta` (date de transmission, catégorie/source).
4.  **Rédiger le Contenu :** Remplacez le contenu à l'intérieur de la `div` `.article-content` par votre nouvel article en français, en conservant le ton technique et analytique. Utilisez les balises `<h2>`, `<h3>`, `<p>`, `<ul>` et `<ol>` pour une structure appropriée.
5.  **Mettre à Jour l'Appel à l'Action (CTA) :** Modifiez le lien et le texte dans la section `.cta-section` pour pointer vers la page pertinente sur cataloguethisweek.com.
6.  **Mettre à Jour les Barres Latérales :** Pour améliorer le maillage interne, ouvrez d'autres pages d'articles pertinents et ajoutez un lien vers votre nouvel article dans le widget "Autres Rapports" à l'intérieur de la barre latérale `<aside>`.
7.  **Lier depuis la Page d'Accueil :** Ouvrez `index.html` et ajoutez un nouveau bloc `<article class="article-card">` dans la section `.articles-grid`, en le liant à votre nouveau fichier HTML. N'oubliez pas de mettre à jour le titre (en français), le résumé, et le `seed` de l'image `picsum.photos` pour en avoir une nouvelle.
