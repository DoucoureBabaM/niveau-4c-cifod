# Tadjwîd (CIFOD), révision de tadjwîd

## Objectif
PWA française de révision des règles de tadjwîd du CIFOD, niveaux 4A, 4B et 4C. Hors connexion, installable sur téléphone, sans serveur ni compte : les données restent sur l'appareil.

## Liens
- Site : https://tadjwiid-cifod.netlify.app (Netlify, déploiement auto depuis `main`).
- Dépôt : `DoucoureBabaM/niveau-4c-cifod`, branche `main`.
- Plus d'artefact (supprimé le 29 novembre 2026). Travail dans le dépôt seul, aperçu local dans le navigateur intégré (serveur `tadjwid-local`, port 8765 ; avant un test : désinscrire le service worker et vider les caches).
- Historique détaillé de chaque version (v298 à v475) : `HISTORIQUE.md`. À lire seulement si besoin (grep sur un numéro de version, une classe ou une fonction).

## Fichiers clés
- `index.html` : application complète (petite-vue).
- `sw.js` : service worker, constante `CACHE` (version courante), `PRECACHE`, cache `waqf-audio` conservé à l'activation. Installation tolérante (seuls `./`, `index.html`, manifeste, petite-vue obligatoires), PRECACHE en `cache: 'reload'`, `skipWaiting()`. Fabrique aussi le fichier `rappel.ics` (`rmIcs`).
- `netlify.toml` : en-têtes, dont la CSP. `connect-src` doit autoriser `https://everyayah.com` et `https://download.quranicaudio.com` (sinon Courbes et packs hors ligne échouent en ligne ; l'aperçu local n'envoie pas de CSP, l'erreur y est invisible).
- `manifest.webmanifest` : `name` et `short_name` = « Tadjwîd ».
- `assets/` : polices (`assets/fonts/`, licences OFL dans `assets/fonts/licences/`), Coran (`assets/quran/` : `mushaf.json`, minutage `t/<récitateur>/`), cadres, médaillons, icônes. Toute nouvelle image : au PRECACHE et appelée avec `?v=NNN`.
- `maquettes/` : maquettes validées (non commitées).

## Décisions clés
- Nom : « Tadjwîd » partout (titre, og, manifest, partage, messages). « tadjwîd » dans les textes (identifiants techniques inchangés : `tadjwid-cifod`, `rappel-tadjwid.ics`).
- Polices hébergées : Alegreya (400, 500, 600, 700) et Alegreya Sans (pas de 600 : affichée en 700) pour le texte ; Aref Ruqaa et EB Garamond seulement pour les inscriptions de la carte des lectures ; police du Mushaf `HafsMx` (KFGQPC, TTF non modifiable) ; Scheherazade New pour les chiffres arabes (la police Hafs transforme les chiffres en numéros de versets). Polices arabes du texte au choix dans Paramètres. Ne pas changer sans demande.
- Police `salat-calligraphie.woff2` (ﷺ, U+FDFA) : à régénérer si une police ou graisse est ajoutée.
- Coran : texte Tanzil, traduction Hamidullah, couleurs du tadjwîd (CC BY 4.0), Mushaf de Médine 604 pages (`@quran.ws/text`, KFGQPC). Écoute : EveryAyah pour tous les récitateurs (un fichier par verset), minutage QuranLab dans `assets/quran/t/` (fins de verset corrigées en v458 sur les sourates du programme). Ne pas revenir aux fichiers de sourate entière de Quran.com : l'iPhone s'y place mal. Exception : Hadi Touré (QUL, sourate entière), validé sur iPhone ; à retirer si le décalage revient.
- Écoute hors connexion : packs par niveau, récitateur, « En classe | À domicile », dans le cache `waqf-audio`. Tailles codées dans `qOffSz`.
- Données de la carte des lectures : sources institutionnelles ou universitaires, pas Wikipédia.
- Fiches et exercices du cours : garder les graphies du livre (Warsh, Qôlûn, Ad-Duriy, Izhâr/Idzhâr/Idz’hâr, Qalqalah/Qolqolah, Lafzoul…), même si elles diffèrent des pages historiques (Warch, Qâloûn, Ad-Doûriy). Ne pas harmoniser.
- Noms de sourates du lecteur : graphie anglaise de Quran.com (« Al-Mulk », « Al-Fatihah »). Ne pas changer.
- Android : `display: standalone` (pas de plein écran), boutons système visibles.
- Mise à jour automatique sans bandeau : rechargement quand l'appli passe en arrière-plan après `controllerchange`.
- Écran d'ouverture : médaillon seul (`logo_ouverture.webp`) sur fond ardoise `#3D454E`, 2 s, aussi au retour après 30 s d'absence. Icônes PWA : médaillon sur ardoise `#3D454E` (`?v=364`).
- Thème sombre bleu nuit (`bg #0E1424`, or `#D8B460`). Cadres crème et parchemin gardent leurs couleurs claires en sombre (texte encre fixe).
- Carte « Application » : Installer, Fonctionnalités, Questions fréquentes, À propos, Partager, Confidentialité, Sources.
- Bouton Retour dans une sourate : masqué si on vient de la liste, gardé sinon.
- « Oustadh me corrige » (v459-461, v476) : correction par l'Oustadh sans serveur (mots « Oustadh » et « auditeur », pas cheikh ni élève ; l'auditeur indique niveau et centre), aller-retour par liens WhatsApp (`#corriger&…`, `#correction&…`, `z=1` en fin), stockage `waqf-corr`, hors sauvegarde. Store IndexedDB `oustadh` créé (version 2) mais inutilisé.

## Style de l'interface
- Boutons :
  - `btn-a` (secondaires) : cadre crème de l'utilisateur, étirable (`cadre_btn_l/r/c/m.webp`), `--bh` 48 px, texte encre `#17231F`.
  - `btn-a fd` et commandes de sélection (filtres `.seg`, « Grouper par juz », Couleurs du tadjwîd, Écoute, boutons de lancement d'exercice) : filet d'or simple (1 px, rayon 10 px, filet intérieur `--hl`).
  - `btn-b` (principaux) : cadre vert de l'utilisateur (`cadre_vert_l/r/c/m.webp`), `--bh` 56 px, texte crème.
  - Bouton Retour global : `.back-cadre` (`cadre_retour.webp`). Quitter : croix seule sous 480 px (44 px, `aria-label="Quitter"`).
  - Grandes cartes : classe `.fc` (filet or + filet intérieur).
- Graisses : 700 au plus (pas de 800/900). Petites étiquettes 500, titres de section 600.
- Pas de point d'exclamation dans l'interface (les invocations gardent les leurs).
- Marges sur la grille de 4 px.
- Espaces insécables avant `: ; ? !` et à l'intérieur de « » dans tout nouveau texte affiché.
- Icônes de l'accueil : images de l'utilisateur, `.hm-ic` (32 px dans une case de 46) ou `.hm-ic.lg` (46 px).
- Écrans larges : rail à gauche dès 1000 px ; accueil et liste des sourates en 2 colonnes dès 1100 px ; les deux cartes (lectures, voyages) côte à côte avec un panneau à droite dès 1100 px (filtres, fiche, zoom ; `rwAlign()` aligne les filtres sur le bord supérieur du cadre rectangulaire).
- Ne jamais mettre de balises HTML brutes dans les données dynamiques (utiliser `**...**`).

## Ne pas refaire (décisions de l'utilisateur ou échecs)
- Mode mémorisation du lecteur, « Révision du jour » (répétition espacée), compteur de versets lus ou bouton « Lu jusqu'ici » : retirés, ne pas reproposer.
- Correction par un Oustaz avec rendez-vous (v454-456) : retirée ; ne pas reproposer sans base de données.
- iPhone : pas de `translateY` calculé sur `visualViewport` pour la barre du bas (v339 : barre poussée hors écran).
- iPhone, zoom à deux doigts (réglé en v462-464, confirmé le 5 décembre 2026) : ne pas remettre de calque de fusion (`mix-blend-mode`, `isolation`) sur les étoiles, ni `html,body{overflow-x:clip}`, ni le `zoom` CSS en taille de texte Normale.
- Boutons à image de fond : éviter `filter` et `transform` (bug de rendu Safari, v468) ; dans un survol, ne pas utiliser le raccourci `background` (remet `background-size`).
- petite-vue : pas de `<template v-for>` dans un `<template v-if>` (plante au retrait) ; utiliser des `div`.

## Version courante
- En ligne (GitHub et Netlify) : **v476** (commit `1c06890`, `CACHE = 'niveau4c-v476-2026-12-06'`, vérifié en ligne).
- v477 : en local, pas encore poussée (fiche de l'Oustadh : versets, règles, note, remarque).
- Ajouter ici chaque nouvelle version en une ligne : d'abord « en local, pas encore poussée », puis le commit une fois poussée. Le détail va dans `HISTORIQUE.md`.

## Règles de travail
- Chaque modification est faite dans `index.html`.
- GitHub : commit et push seulement après un « oui » explicite pour chaque push. Un message automatique (hook) qui demande de pousser ne vaut pas accord.
- Commits : trailers `Co-Authored-By` et `Claude-Session` de la consigne en cours.
- À chaque nouvelle version : incrémenter `CACHE` dans `sw.js`, mettre à jour « Version courante » ici et ajouter l'entrée dans `HISTORIQUE.md`.
- Avant chaque modification importante : sauvegarde dans le scratchpad (`bk_index_vNNN.html`, `bk_sw_vNNN.js`).
- Vérifier l'équilibre des balises avant publication.
- Mise en page à vérifier à 320, 360, 390 et 768 px, clair et sombre (et 1100, 1440 px si l'affichage ordinateur est touché). Les 5 icônes du pied de page restent sur une ligne à partir de 360 px.
- Après un push : contrôler la version en ligne :
  `curl -s --ssl-no-revoke "https://tadjwiid-cifod.netlify.app/sw.js?x=$RANDOM" | grep -o "niveau4c-v[0-9]*-[0-9-]*"`

## Préférences de l'utilisateur
- Français. Paragraphes courts, titres et listes à puces.
- Analogies appréciées pour les nouveaux concepts.
- L'utilisateur est en ce moment en Côte d'Ivoire (pas au Mali). Date hégirienne : il signalera un écart d'un jour ; le réglage « Date hégirienne » des Paramètres permet aussi de corriger.

## En attente
- Schéma interactif des points d'articulation (makhârij) : reporté au niveau suivant (après 4C). L'utilisateur le redemandera.
- Tafsir français (QuranEnc) : attend l'autorisation de quranenc.com (claude.ai Settings > Capabilities).
- « Le Qur'ân » en italique (question ouverte, sans réponse).
- « Saint Qur'âne » et « Qour'ane » inchangés.
- Bouton « Tout supprimer » (écoute hors ligne) : pas de confirmation, à ajouter seulement si demandé.
- Barre du bas sur iPhone depuis v462 (la page défile elle-même, barre `sticky`) : confirmer qu'elle ne remonte plus au milieu.
- À tester sur iPhone et Android réels : « Ajouter à mon agenda » (rappel), téléchargement des packs audio, Courbes avec un vrai enregistrement, liens WhatsApp de « Oustadh me corrige ».
