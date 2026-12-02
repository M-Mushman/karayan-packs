# Cahier des charges — Présentation à projeter (cœur de SCRIBB)

Version 0.1 du 2026-12-02. Écrit par azoth (forge des packs pro, tranche T7), pour laptop, qui réalise.
Capacité du registre : `presentation`. Packs qui l'attendent aujourd'hui : chercheur, étudiant,
enseignant, consultant, assistant de direction (5 sur 10).

## 1. Le besoin

Transformer une note, un plan ou un document du fil en une suite de diapositives, la projeter en
plein écran, puis l'exporter. Cas tirés des descriptions de métiers :

| Métier | Cas |
|---|---|
| Enseignant | projeter un support de cours en classe ; le reprendre l'année suivante |
| Chercheur | présenter un cours ou un résultat à partir de son cahier de laboratoire |
| Étudiant | présenter un travail, un rapport de travaux pratiques, une soutenance |
| Consultant | présenter un état de l'art ou un rapport à un client, en pptx |
| Assistant de direction | présenter un rapport à un conseil d'administration |

## 2. Ce que l'écran doit permettre

1. **Créer** une présentation depuis : une note, le plan d'un document, une réponse de SAFO, ou à
   partir de rien.
2. **Éditer** les diapositives : titre, puces, texte court, image, schéma (bloc rendu par SCRIBB),
   formule, citation numérotée avec sa source, notes de l'orateur.
3. **Réordonner** les diapositives par glisser-déposer ; dupliquer, supprimer.
4. **Projeter** : plein écran sur un second écran, notes de l'orateur sur l'écran principal,
   minuteur, navigation au clavier et à la télécommande (touches flèches, page suivante).
5. **Exporter** : PDF (une diapositive par page), pptx, odp. Les sources citées sont reprises sur
   une dernière diapositive.
6. **Demander à SAFO** de proposer une présentation à partir d'un contenu, ou de raccourcir une
   diapositive trop chargée. SAFO propose, l'utilisateur garde la main ; rien n'est remplacé sans
   son accord.

## 3. Données

- Une présentation est une note du coffre, en Markdown, lisible sans SCRIBB : une diapositive par
  section séparée par `---`, notes de l'orateur dans un bloc dédié. Format exact à choisir par
  laptop ; il doit rester du texte et se relire dans un éditeur ordinaire.
- Elle entre dans BABBEL comme les autres notes (recherche, liens).
- Les images et schémas restent des fichiers du coffre, référencés.

## 4. Ce qu'un pack doit pouvoir régler

- Un ou plusieurs **gabarits** (mise en page, polices, couleurs, logo), livrés comme fichiers du
  pack, en lecture seule. Exemple : gabarit « cours » de l'enseignant, gabarit « rapport client » du
  consultant.
- Des **modèles de présentation** (suite de diapositives vides avec leurs titres), par exemple
  « soutenance » pour l'étudiant.
- Aucun code de pack ne s'exécute dans cet écran.

## 5. Contraintes

- Fonctionne hors ligne (projection et export compris).
- Respecte le contrat de design KARAYAN et la règle « tout texte visible est un bouton » pour
  l'interface d'édition ; les diapositives projetées suivent le gabarit.
- Accessible : contraste suffisant des gabarits livrés, taille de police minimale en projection.
- Langues de l'interface : celles de SCRIBB.

## 6. Hors périmètre de cette version

Animations et transitions, vidéo intégrée, présentation partagée en direct à distance, coédition.

## 7. Recette

1. Depuis la note d'un plan à quatre parties, créer une présentation : quatre diapositives de
   titres, plus une de sources.
2. Projeter sur un second écran avec les notes sur le premier ; naviguer au clavier.
3. Exporter en PDF, pptx et odp ; ouvrir chaque fichier dans LibreOffice sans erreur.
4. Installer un pack de recette qui livre un gabarit ; l'appliquer sans reconstruire SCRIBB.
5. Relire le fichier de la présentation dans un éditeur de texte : il est lisible.
