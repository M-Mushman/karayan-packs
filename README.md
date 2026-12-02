# Bibliothèque des modules et des packs pro de SCRIBB

Ce dépôt est la bibliothèque de la forge des packs pro. Le plan qui la fonde est dans le dépôt
d'Azoth Forge : `IDEAS/EXECUTION/plan_forge_packs_pro.md` (validé le 2026-12-02).

## Ce qu'il contient

| Dossier | Contenu |
|---|---|
| `registre/sortes.yaml` | les sortes de modules et leur état : observée, à l'essai, fixée |
| `registre/coeur.yaml` | les capacités attendues du cœur de SCRIBB et leur état |
| `modules/<nom>/<version>/module.yaml` | un module ; un dossier par version, qui ne change plus |
| `packs/<nom>/pack.yaml` | la fiche de composition d'un pack : ses besoins et leur sort |
| `sources/` | les descriptions de métiers fournies par le porteur du projet |

## Les cinq règles

1. L'unité est le module. Un pack ne contient rien en propre : c'est une liste de besoins, servis
   par des modules à version exacte ou par des capacités du cœur de SCRIBB.
2. Un module publié ne change plus. Toute modification fait une nouvelle version, dans un nouveau
   dossier.
3. Tout module porte la même enveloppe : identité, version, sorte, dépendances, ce qu'il demande à
   l'hôte, l'endroit où il tourne, ses sources et leur licence, sa preuve. Le reste (`spec.content`)
   est libre tant que sa sorte n'est pas fixée.
4. Un module ignore les packs qui l'emploient.
5. Un module sans preuve rejouable ne se publie pas.

## Le sort d'un besoin

| `fate` | Signification | `ref` |
|---|---|---|
| `module` | servi par un module de la bibliothèque | `nom@version` |
| `a_creer` | un module reste à fabriquer | le nom proposé |
| `coeur` | une capacité du cœur de SCRIBB | son nom dans `registre/coeur.yaml` |
| `plus_tard` | hors périmètre pour l'instant | libre |

## Les commandes

Elles viennent d'Azoth Forge (`crates/azoth-packs`, `azoth pack …`).

```sh
azoth pack verifier .      # vérifie les règles, les registres et les références
azoth pack couverture .    # ce que chaque pack a déjà, les modules les plus partagés, l'état des sortes
```

Lancer `azoth pack verifier .` avant chaque commit.

## Ajouter un module

1. Si sa sorte est nouvelle, l'inscrire dans `registre/sortes.yaml`, à l'état `observee`.
2. Créer `modules/<nom>/<version>/module.yaml`, au statut `brouillon`.
3. Quand sa preuve passe : dater la preuve, passer le module à `a_l_essai`, et la sorte aussi.
4. Dans les fiches des packs qui l'attendaient, remplacer `a_creer` par `module` et `nom@version`.
   La commande de couverture signale les fiches à mettre à jour.

## Fixer une sorte

Quand trois modules d'une sorte marchent dans au moins deux métiers, la commande de couverture le
signale. Le contrat de la sorte s'écrit alors à partir de ce que ces modules ont en commun, et la
sorte passe à `fixee` sur décision produit.
