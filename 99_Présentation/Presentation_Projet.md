# Projet Star Wars Vault
## L'Ordre de Visionnage Ultime

---

## 💡 (Pourquoi ce projet ?)

**Mon expérience personnelle :**
J'ai découvert la saga en suivant l'**ordre de sortie cinéma**. Tout allait bien jusqu'à ce que je veuille regarder les nouvelles séries...
J'ai réalisé trop tard que l'histoire était morcelée et que des événements cruciaux se passaient *entre* les films que j'avais déjà vus.

**Le Déclic :**
Cette frustration de ne pas avoir la "vue d'ensemble" m'a poussé à créer ce que j'aurais aimé avoir à mes débuts : **un outil capable de remettre de l'ordre dans le chaos.**

---

## 🎯 Objectif du Projet

Créer un guide interactif pour aider les nouveaux spectateurs (et les fans perdus) à mieux comprendre l'univers.

**La Problématique résolue :**
- ❌ **Ordre de Sortie** : Mène à des allers-retours temporels confus (1977 -> 1999 -> 2015).
- ✅ **Ordre Chronologique** : Permet de suivre l'évolution logique des personnages et de l'histoire.

---

## 🛠️ Architecture Technique

- **Organisation** : Méthode PARA (`00_Méta`, `10_Univers`, `20_Technique`...)
- **Données** : Récupération semi-automatisée (CSV) et structuration YAML.
- **Plugins Clés** :
	- *Dataview* : Pour générer les listes dynamiques.
	- *Templater* : Pour standardiser mes fiches.
	- *Canvas* : Pour visualiser la timeline graphique.

---

## 📊 Démonstration : Le Dashboard

> Ici, je montre comment le Vault trie automatiquement les films.

Le tableau de bord utilise **Dataview** pour comparer deux visions :
1. **Le Chaos** : L'ordre de sortie (celui qui m'a perdu).
2. **La Logique** : L'ordre narratif (celui que je recommande).

---

## 🕸️ Visualisation (Canvas)

Le **Canvas** permet de comprendre les liens complexes entre les œuvres.
*(Démonstration du fichier "Grande Chronologie" qui relie les films entre eux)*

---

## Conclusion

Ce Vault est plus qu'une simple liste de films : c'est une **base de connaissance évolutive pour maîtriser un univers complexe.

**Merci de votre attention.**