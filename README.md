# Anti-OCR Studio

**[▶ Ouvrir l’application Anti-OCR Studio](https://xcn02.github.io/AntiOCR/)**

> Le lien nécessite l’activation de GitHub Pages et la publication du fichier index.html.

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

## Principes techniques et méthodes à expérimenter

Un OCR analyse une image, identifie les zones de texte, puis reconnaît les caractères et reconstitue les mots. Les moteurs peuvent corriger certains défauts avant reconnaissance. La [documentation technique de Tesseract](https://tesseract-ocr.github.io/tessdoc/ImproveQuality.html) décrit notamment le redimensionnement, le seuillage adaptatif, le nettoyage et la correction de l'inclinaison.

| Méthode | Principe | Limite principale |
|---|---|---|
| Rasterisation | Remplacer le contenu vectoriel et textuel par une image | Un OCR peut recréer une couche texte |
| Bruit | Introduire des variations de luminosité ou de couleur | Les filtres de nettoyage peuvent les supprimer |
| Déformation locale | Modifier légèrement la géométrie des glyphes | Risque de gêner la lecture humaine |
| Microcoupures | Interrompre certains traits des lettres | Les opérations morphologiques peuvent restaurer les traits |
| Motifs parasites | Ajouter des lignes, trames ou textures | Le seuillage et la séparation du fond peuvent les éliminer |
| Décalage des caractères | Modifier leur alignement relatif | Les moteurs tolèrent certaines irrégularités |
| Érosion et dilatation | Modifier l'épaisseur des traits | Peut rendre les petits caractères illisibles |
| Résolution et compression | Réduire les détails disponibles | Peut dégrader les plans, chiffres et annotations |
| Typographie anti-OCR | Utiliser des glyphes inhabituels | Nécessite généralement de modifier le document source |
| Perturbations adversariales | Optimiser une perturbation pour un modèle donné | Transfert incertain vers d'autres moteurs |

### Stratégie de développement

Tester chaque traitement isolément avant de les combiner. Conserver un original intact, des paramètres reproductibles et une résolution de sortie indépendante du zoom. Comparer les documents à taille réelle et à l'impression. Les plans, tableaux, signatures et petits caractères doivent faire l'objet de tests distincts.

### Mesures

- CER : distance d'édition entre transcription et référence, divisée par le nombre de caractères de référence.
- WER : même principe au niveau des mots.
- Lisibilité humaine : contrôle des chiffres, accents et informations techniques.
- Robustesse : répéter après nettoyage, redimensionnement et compression du document.
- Comparer plusieurs moteurs : une baisse de performance de Tesseract ne prouve pas une baisse équivalente chez Adobe.


## Outils existants et pistes de recherche

- [NyankoTools](https://nyankotools.com/en/tools/ocr-protect-image/) : outil de brouillage d'images.
- [Anti-OCR Studio (extension Chrome)](https://chromewebstore.google.com/detail/anti-ocr-studio/epnjmlcckigmmapmmiffphbnpiddfkaa).
- [Image-Anti-OCR](https://github.com/BruceWind/Image-Anti-OCR) : projet de traitement d'images.
- [Anti-OCR (jdhao)](https://github.com/jdhao/anti-ocr) : piste expérimentale.
- ZXX Font : approche typographique anti-OCR.
- ImageMagick, GIMP, OpenCV et Pillow : outils généralistes de traitement d'image.
- [Legibility vs. Extractability](https://openrepository.aut.ac.nz/items/88371f0d-0b46-492f-86e9-c297836e1135) : piste bibliographique sur les défenses visuelles.

Ces références issues de la recherche initiale restent à vérifier et à comparer expérimentalement.

### Approche complémentaire : Sans AI

[Sans AI (RMIT University)](https://www.rmit.edu.au/about/schools-colleges/media-and-communication/industry/sans-ai) propose une approche typographique visant à rendre l’extraction directe du texte difficile en modifiant la correspondance entre caractères encodés et glyphes affichés. Le texte conserve son apparence et sa netteté, mais le copier-coller ou l’extraction automatique peuvent produire des caractères incohérents.

Contrairement à Anti-OCR Studio, cette approche ne cherche pas à perturber la reconnaissance optique des caractères : un OCR appliqué au rendu visuel peut toujours reconstituer le texte. Anti-OCR Studio privilégie la rasterisation et les perturbations graphiques. Les deux approches répondent donc à des besoins différents. Sans AI est cité à titre de référence complémentaire, sans intégration prévue à ce stade.

## Fonctionnalités V0.1

- Import PDF multipage, PNG et JPEG.
- Résolution réglable, profils léger, équilibré et fort.
- Quatre traitements cumulables : bruit, déformation, microcoupures et motifs parasites.
- Aperçu original / brouillé, navigation et zoom.
- Export PDF image sans couche textuelle.
- Comparaison OCR de la page courante avec Tesseract, en français ou anglais.

## Nouveautés V0.2

Cinq filtres supplémentaires : trame quadrillée, érosion des traits sombres, dilatation des traits sombres, déformation verticale et artefacts JPEG. Chaque réglage est désactivable à zéro. Un bouton remet tous les filtres à zéro. Les profils ont été étendus et les fonctions V0.1 conservées. La compression JPEG simule des artefacts avant l'export PNG dans le PDF ; elle ne constitue pas un réglage direct du poids du fichier final.

Version publiée dans index.html ; tests navigateur et Adobe encore à effectuer.

## Nouveautés V0.3

- Formats acceptés affichés sous l’import : PDF, PNG, JPEG.
- Banc d’essai sur la page courante : neuf filtres isolés, trois profils et réglages actuels.
- Comparaison Tesseract avec une référence OCR originale, limitée à 6000 caractères normalisés.
- Application des paramètres de chaque résultat et interruption entre deux tests.
- Pas encore de recherche automatique exhaustive ni de mesure de lisibilité humaine.

## Nouveautés V0.4

- Mention des formats acceptés en petits caractères directement sous le bouton d’importation.
- Filigrane facultatif intégré aux pixels lors de l’export, texte et opacité réglables.
- Restrictions de copie et de modification via les permissions PDF de jsPDF, avec mot de passe propriétaire et impression autorisée.
- Ces restrictions ne constituent pas une protection contre l’OCR. Le filigrane n’est pas encore inclus dans l’aperçu ni le benchmark. Compatibilité des permissions à tester dans Acrobat.

## V0.5.1 — Filigrane et validation de l’export

Filigrane répété ou centré, texte, couleur, taille, angle, espacement et opacité réglables, aperçu et export multipage. Le benchmark isole les filtres sans filigrane et ajoute un test du filigrane seul si activé. L’export réouvre le PDF généré avec PDF.js, contrôle le nombre de pages, la lecture des opérateurs et l’absence de texte extractible avant téléchargement. Un lien de secours et un statut d’export sont disponibles. Validation en navigateur et compatibilité Acrobat encore à confirmer ; le traitement multifichier et le hors-ligne restent à développer.

## V0.5.2 — Correctif export et interface

Chargement de jsPDF à la demande avec trois CDN de secours (jsDelivr, cdnjs et unpkg), délai maximal par tentative et diagnostic explicite. Le filigrane est replié par défaut dans une section facultative, sans suppression de réglages. Le correctif reste à valider dans un navigateur ; les dépendances ne sont pas encore hébergées localement.

## Architecture

HTML, CSS et JavaScript natifs, PDF.js pour la rasterisation, Canvas pour les traitements, jsPDF pour l'export et Tesseract.js pour le test OCR. Aucun backend nécessaire. Les bibliothèques et modèles sont chargés depuis des CDN ; le code applicatif ne transmet pas les documents à un serveur. Le fonctionnement hors ligne complet n'est pas encore prévu.

## Installation

Publier index.html à la racine du dépôt. Dans Settings > Pages, choisir Deploy from a branch, main, / (root). Adresse attendue après activation : https://xcn02.github.io/AntiOCR/

## Protocole de validation

Comparer les transcriptions avant/après sur des documents non confidentiels représentatifs, avec Tesseract, Adobe Acrobat et plusieurs services OCR. Mesurer le taux d'erreur caractère et mot par rapport à une transcription de référence, ainsi que la lisibilité humaine et le poids du PDF. Le score intégré de V0.1 compare seulement les deux transcriptions Tesseract (6000 caractères maximum) : ce n'est pas une mesure absolue de protection.

## Limites

Un premier essai utilisateur sous Adobe Acrobat XI indique une gêne notable de l’OCR. Ce résultat qualitatif ne constitue pas un benchmark reproductible ni une validation générale. Aucune garantie contre les OCR modernes, les modèles multimodaux ou la retranscription manuelle. Le brouillage peut dégrader l'accessibilité et la qualité d'impression. Ne remplace pas le chiffrement ni le contrôle d'accès. Depuis V0.4, restrictions PDF facultatives avec mot de passe propriétaire ; pas de mot de passe d’ouverture.

.
