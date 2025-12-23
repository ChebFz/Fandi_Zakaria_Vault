# 📘 Documentation Technique du Projet Star Wars

## 1. Choix du Thème
L'objectif est de créer un "Compendium" interactif pour gérer le visionnage de la saga Star Wars. La complexité de la chronologie (ordre de sortie vs ordre chronologique de l'histoire) en fait un projet idéal pour utiliser et comprendre les liens et des requêtes dynamiques d'Obsidian.

## 2. Structure du Vault
L'organisation respecte la méthodologie *PARA* adaptée :
- **00_Méta** : Pages de gestion (Dashboard, Accueil).
- **10_Univers** : Base de données de contenu (1 note = 1 œuvre).
- **20_Technique** : Les rouages (Templates, Scripts, Données brutes).
- **30_Ressources** : Médias (Images).

## 3. Stack Technique & Plugins
Les fonctionnalités avancées reposent sur :
- **Dataview (Plugin)** : Utilisé pour générer le Dashboard dynamique. Il permet de requêter les pages ayant le tag `#oeuvre` et de les trier par `date_sortie` ou `chronologie`.
- **Templater (Plugin)** : Pour standardiser la création des fiches films via le modèle `T_Oeuvre`.
- **Canvas (Core)** : Utilisé pour visualiser la *Timeline* chronologique et les liens narratifs entre les films.
- **CSS Personnalisé** : Un snippet `starwars.css` a été développé pour modifier les variables `--h1-color` et `--link-color`, offrant une immersion visuelle immédiate.

