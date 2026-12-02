# Cahier des charges — Tableau blanc (cœur de SCRIBB)

Version 0.1 du 2026-12-02. Écrit par azoth (forge des packs pro, tranche T7), pour laptop, qui réalise.
Capacité du registre : `tableau-blanc`. Demandé explicitement par le chercheur ; rangé au cœur par
décision produit du 2026-12-02 parce que son usage dépasse un métier (enseignant, étudiant,
assistant de direction, écrivain en sont des utilisateurs probables).

## 1. Le besoin

Une surface libre où l'on pose et relie des éléments : pour réfléchir, expliquer en cours, préparer
une expérience, organiser des idées. Cas :

| Métier | Cas |
|---|---|
| Chercheur | esquisser un montage expérimental, relier des hypothèses, garder la trace dans le cahier de laboratoire |
| Enseignant | expliquer au tableau pendant un cours projeté |
| Étudiant | réviser en reliant des notions |
| Assistant de direction | poser des idées en vrac puis les regrouper |

## 2. Ce que l'écran doit permettre

1. **Poser** : texte libre, formes simples (rectangle, ellipse, flèche, trait), dessin à main levée
   (souris, stylet, écran tactile), image, formule, et **renvoi vers une note** du coffre (carte
   cliquable qui ouvre la note).
2. **Relier** deux éléments par une flèche qui suit leurs déplacements.
3. **Organiser** : déplacer, redimensionner, grouper, aligner, couleurs en petit nombre, plan
   infini avec zoom et déplacement.
4. **Annuler et rétablir**, sans limite pratique dans la séance.
5. **Projeter** le tableau en plein écran et continuer d'y dessiner (cours).
6. **Exporter** en PNG, SVG et PDF ; **insérer** le tableau, ou une zone, comme image dans une note.
7. **Demander à SAFO** de regrouper les éléments par thème ou de transformer le tableau en plan de
   note. SAFO propose, l'utilisateur accepte ou non.

## 3. Données

- Un tableau est un fichier du coffre, dans un format texte ouvert et documenté (JSON). Laptop
  choisit le format ; s'il reprend un format existant et ouvert, le dire.
- Le texte des éléments entre dans BABBEL (recherche) ; les renvois vers des notes comptent comme
  des liens.

## 4. Ce qu'un pack doit pouvoir régler

- Des **bibliothèques de formes** livrées en fichiers (exemple : verrerie de laboratoire pour le
  chercheur, symboles de schéma électrique).
- Des **fonds** (quadrillage, portée, carte).
- Aucun code de pack ne s'exécute dans cet écran.

## 5. Contraintes

- Fonctionne hors ligne. Fluide sur un poste de 8 Go sans carte graphique, avec quelques centaines
  d'éléments.
- Contrat de design KARAYAN pour les barres d'outils ; la surface elle-même est libre.
- Saisie au stylet : pression facultative, pas exigée.

## 6. Hors périmètre de cette version

Coédition en temps réel, reconnaissance de l'écriture manuscrite, export vers des formats
propriétaires.

## 7. Recette

1. Poser vingt éléments de chaque sorte, en relier dix, déplacer ; les flèches suivent.
2. Fermer et rouvrir SCRIBB : le tableau est identique.
3. Exporter en PNG, SVG, PDF ; insérer une zone dans une note.
4. Cliquer sur un renvoi : la note s'ouvre.
5. Installer un pack de recette qui livre une bibliothèque de formes ; l'utiliser sans reconstruire
   SCRIBB.
6. 300 éléments sur un poste de 8 Go sans carte graphique : déplacement sans saccade visible.
