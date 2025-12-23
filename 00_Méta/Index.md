# 🌌 Star Wars Vault - Tableau de Bord

## ❌ Ordre de Sortie (Le "Chaos")
*L'ordre de sortie brise totalement la chronologie : il nous force à faire des sauts constants entre le futur et le passé (de l'an 0 à l'an -32), rendant l'évolution politique et humaine de la galaxie impossible à suivre logiquement.*

```dataview
TABLE without id 
  link(file.link, titre) as "Titre", 
  date_sortie as "Année Sortie", 
  chronologie_univers as "Epoque (Histoire)"
FROM "10_Univers/Films"
WHERE type = "Film" OR type = "Serie"
SORT date_sortie ASC
```

---

## ✅ L'Ordre Recommandé (La Logique)
*Cet ordre narratif reconstitue la véritable fresque historique : il permet de vivre la montée et la chute de l'Empire de manière fluide, en suivant l'évolution des personnages de la jeunesse d'Anakin jusqu'à l'héritage final des Skywalker.*

```dataview
TABLE without id 
  ("![](" + poster + ")") as "Affiche",
  link(file.link, titre) as "Titre", 
  chronologie_univers as "Epoque",
  choice(vu, "✅", "❌") as "Vu ?"
FROM "10_Univers/Films"
WHERE type = "Film" OR type = "Serie"
SORT ordre_histoire ASC
```