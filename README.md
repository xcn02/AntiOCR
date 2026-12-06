# Anti-OCR Studio — V0.1

Application web expérimentale destinée à limiter la récupération automatique du texte de documents PDF et images par les OCR conventionnels (Adobe Acrobat, Tesseract et services en ligne), tout en préservant leur lisibilité humaine.

## Les différentes méthodes

| Méthode | Potentiel contre l'OCR classique | Impact visuel |
|---|---|---|
| Rasterisation du PDF | Faible seule | Faible |
| Restrictions de copie PDF | Nul contre la reconnaissance d'image | Aucun |
| Bruit numérique | Variable | Faible à modéré |
| Déformation locale | Variable | Faible à modéré |
| Microcoupures des caractères | Variable | Faible à modéré |
| Motifs parasites | Variable | Modéré |
| Réduction de résolution | Variable | Modéré |
| Polices anti-OCR | Variable | Modéré à fort |
| Perturbations adversariales | Dépend du moteur ciblé | Variable |
| Combinaison des méthodes | À évaluer | Variable |

Ces appréciations sont des hypothèses de travail, non des résultats de benchmark. Une restriction de copie ne bloque pas la reconnaissance optique d'une page affichée.

## Outils existants et pistes de recherche

- [NyankoTools](https://nyankotools.com/en/tools/ocr-protect-image/) : outil de brouillage d'images.
- [Anti-OCR Studio (extension Chrome)](https://chromewebstore.google.com/detail/anti-ocr-studio/epnjmlcckigmmapmmiffphbnpiddfkaa).
- [Image-Anti-OCR](https://github.com/BruceWind/Image-Anti-OCR) : projet de traitement d'images.
- [Anti-OCR (jdhao)](https://github.com/jdhao/anti-ocr) : piste expérimentale.
- ZXX Font : approche typographique anti-OCR.
- ImageMagick, GIMP, OpenCV et Pillow : outils généralistes de traitement d'image.
- [Legibility vs. Extractability](https://openrepository.aut.ac.nz/items/88371f0d-0b46-492f-86e9-c297836e1135) : piste bibliographique sur les défenses visuelles.

Ces références issues de la recherche initiale restent à vérifier et à comparer expérimentalement.

## Fonctionnalités V0.1

- Import PDF multipage, PNG et JPEG.
- Résolution réglable, profils léger, équilibré et fort.
- Quatre traitements cumulables : bruit, déformation, microcoupures et motifs parasites.
- Aperçu original / brouillé, navigation et zoom.
- Export PDF image sans couche textuelle.
- Comparaison OCR de la page courante avec Tesseract, en français ou anglais.

## Architecture

HTML, CSS et JavaScript natifs, PDF.js pour la rasterisation, Canvas pour les traitements, jsPDF pour l'export et Tesseract.js pour le test OCR. Aucun backend nécessaire. Les bibliothèques et modèles sont chargés depuis des CDN ; le code applicatif ne transmet pas les documents à un serveur. Le fonctionnement hors ligne complet n'est pas encore prévu.

## Installation

Publier index.html à la racine du dépôt. Dans Settings > Pages, choisir Deploy from a branch, main, / (root). Adresse attendue après activation : https://xcn02.github.io/AntiOCR/

## Protocole de validation

Comparer les transcriptions avant/après sur des documents non confidentiels représentatifs, avec Tesseract, Adobe Acrobat et plusieurs services OCR. Mesurer le taux d'erreur caractère et mot par rapport à une transcription de référence, ainsi que la lisibilité humaine et le poids du PDF. Le score intégré de V0.1 compare seulement les deux transcriptions Tesseract (6000 caractères maximum) : ce n'est pas une mesure absolue de protection.

## Limites

Prototype non validé contre Adobe Acrobat. Aucune garantie contre les OCR modernes, les modèles multimodaux ou la retranscription manuelle. Le brouillage peut dégrader l'accessibilité et la qualité d'impression. Ne remplace pas le chiffrement ni le contrôle d'accès. Pas de protection PDF par mot de passe intégrée.

## Feuille de route

- V0.2 : améliorer les algorithmes et la lisibilité.
- V0.3 : optimisation automatique et benchmarks.
- V0.4 : filigrane et restrictions PDF complémentaires.
- V0.5 : traitement multifichier et dépendances locales pour le hors-ligne.

Les évolutions sont proposées, non implémentées.
