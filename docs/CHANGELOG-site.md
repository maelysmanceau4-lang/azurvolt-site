# Journal des changements du site (non publié)

## 09/11/2026 – Lot 1 (corrections rapides)
- Barre mobile : Appeler, WhatsApp, Photo (le SMS reste dans le formulaire et le pied de page). Bouton WhatsApp dans le haut de l'accueil.
- Légende « Électricien titulaire du CAP » sur la photo de Yoni : texte clair (il était bleu sur fond sombre).
- Page anglaise : barre du haut traduite.
- Accueil : icône ajoutée à la carte « Des travaux en vue ? ».
- Cartes de contact : « Yoni Ayache, électricien, CAP Électricien » (le mot « artisan » attend la validation de la Chambre des métiers ; mentions légales inchangées).
- Poids : logo en WebP, polices en WOFF2 (WOFF gardé en secours), fichiers inutilisés styles-v14.css et script-v14.js supprimés.
- Feuille de style : styles.css?v=16.5.

## 12/11/2026 – Harmonisation des pages intérieures (branche harmonisation-pages, non publié)
- 25 pages : fond quadrillé bleu ciel, un mot du titre surligné en jaune, photo encadrée et inclinée avec éclair et pastille jaune, comme l'accueil. Aucun texte existant modifié.
- Pastilles : prix repris du texte de la même page (110 / 120 / 130 €) ou « devis gratuit » / « prix annoncé ». Un prix qui change = une pastille de plus à corriger (pages villes, dépannage, prise, sèche-serviette, éclairage, tarifs, zones).
- Pages sans photo (chauffe-eau et VMC, éclairage, gâche, clim, portail, English) : carte Yoni (14 ans, CAP, 7 j sur 7), à remplacer par de vraies photos au lot 3.
- Boutons du haut de page et carte « On en parle ? » : WhatsApp à la place du SMS (pages en français). Le SMS reste dans le pied de page.
- Titres du corps plus grands avec barre jaune, prix des cartes tarifs surlignés.
- Feuille de style : styles.css?v=16.7.

## 13/11/2026 – Finitions et étiquettes sobres (branche harmonisation-pages, non publié)
- Finitions sur les 32 pages : carte de contact identique partout (photo, Appeler, WhatsApp, « Envoyer une photo »), icônes des boutons, fil d'Ariane, données Google (8 communes), photo du haut chargée en priorité, photo en double retirée sur 5 pages villes, WhatsApp avant SMS dans le pied de page.
- 4 textes : « Devis gratuit sur photos » (accueil), « borne de recharge » retirée (tableau), « Parlez à Yoni » (7 pages), « Pour aller plus loin » (5 pages).
- Étiquette des pages intérieures en version sobre (plaque blanche droite, filet jaune) à la place de la pastille jaune penchée, jugée trop « promo » par Maëlys. La pastille jaune reste sur l'accueil. Version jaune : commit 35c8002.
- Carte Yoni : « Électricien à Cannes » sous le nom, pour ne plus écrire « CAP électricien » deux fois.

## 14/11/2026 – Étiquette jaune partout
- Maëlys choisit la pastille jaune penchée sur toutes les pages (accueil inchangé). Les 22 pages intérieures repassent de la plaque blanche sobre à la pastille jaune. Carte Yoni : « Électricien à Cannes » conservé sous le nom.
- Feuille de style : styles.css?v=16.8.

## 14/11/2026 – Éclair dessiné et bandeau 110 € (branche eclair-dessine, non publié)
- Éclair jaune dessiné (comme sur Insta) à la place de l'émoji, sur toutes les pages. styles.css?v=16.9.
- Bandeau « Forfait dépannage 110 € » de l'accueil repris sur dépannage, tarifs et électricien Cannes. Surlignage jaune des prix des cartes tarifs retiré (Maëlys ne l'aime pas).

## 14/11/2026 – Nouvelle photo de prise (branche photo-prise, non publié)
- Photo de prise nettoyée par Maëlys, recadrée 4:5 (prise-nette-960/780.webp), pour l'accueil et la page Prises et interrupteurs. Attend son oui.
- Photo de prise redressée (correction de perspective, plaque d'aplomb) et recadrée avec la prise entière : prise-nette-960.webp (page Prises, inclinaison du cadre compensée) et prise-nette-tuile-780.webp (accueil).

## 14/11 (icônes renard bleu ciel, branche icones-bleu-ciel, NON publié)
- Favicon, apple-touch-icon, icon-192/512 = renard fond bleu ciel. En-tête et image de partage inchangés (demande de Maëlys).

## 03/12/2026 – Page gâche électrique enrichie (objectif page 1)
- /gache-electrique-cannes/ : sections pose étape par étape, solution selon l'accès (portillon, porte de hall, porte vitrée/ventouse, portail motorisé), signes de remplacement, photos à envoyer, quartiers et communes. FAQ 6 → 10 questions (JSON-LD à jour). Meta description revue. Carte visite 60 / 70 / 80 € (Grasse manquait). Bloc « Un autre besoin » : portail/volet/interphone à la place de rénovation.
- Liens internes avec l'ancre « pose de gâche électrique » : accueil (liens + FAQ), portail/volet/interphone, 8 pages villes. Aucun prix ni photo ajouté.

## 03/12/2026 – Pages villes rendues uniques (branche claude/project-thread-t54byj)
- 8 pages villes : intro propre à chaque commune (quartiers, types de logements), pannes courantes adaptées, petits travaux adaptés, nouvelle section « Venir chez vous » (accès depuis Cannes, code/stationnement), 1 question FAQ propre à la ville (FAQ JSON-LD mise à jour). Question générique « diagnostic » retirée (déjà couverte). Ressemblance moyenne entre pages : 89 % → 67 %.
- Théoule : vraies réalisations (broyeur + 2 chauffe-eau). Grasse : contacteur remplacé (photo après seulement) + extrait avis PagesJaunes du client.
- JSON-LD Service : « rénovation » retiré, zone = la commune seule.
- Liens internes vers les villes : accueil (tuile broyeur → Théoule), installation (broyeur → Théoule), dépannage (noms de villes en liens), mise en sécurité (bloc « Dans votre commune »).
- Basé sur la PR #17 (liens « pose de gâche électrique » gardés).
