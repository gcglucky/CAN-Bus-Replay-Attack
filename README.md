# Résilience d’un tableau de bord CAN virtuel

Deux captures d’ICSim permettent de comparer la position de l’aiguille dans un exercice de rejeu en simulation. L’étude porte sur la lecture des indices visibles et sur les limites de cette preuve.

## Architecture de l’observation

```mermaid
flowchart LR
    A[Réseau CAN virtuel] --> B[Tableau de bord ICSim]
    B --> C[Capture de référence]
    B --> D[Capture en activité]
    C --> E[Comparaison visuelle]
    D --> E
    E --> F[Écart de position observable]
```

## Démonstration visuelle

| Vue de référence | Vue en activité |
| --- | --- |
| ![Aiguille près de zéro](demo_replay.png) | ![Aiguille au-dessus du zéro](demo_replay_action.png) |
| L’aiguille rouge est presque horizontale. | L’aiguille rouge se déplace vers une graduation supérieure. |

Ouvrir [la première capture](demo_replay.png) et [la seconde](demo_replay_action.png) à la même échelle. Repérer le centre du cadran, puis comparer la pointe rouge à la graduation zéro. Le repère fixe évite de confondre un déplacement de la fenêtre avec un mouvement de l’aiguille.

## Résultats et limites

**Deux images, deux positions distinctes.** Ces captures archivées montrent un changement d’affichage dans le simulateur. Elles ne suffisent pas à attribuer ce changement au seul rejeu, à mesurer un délai de réaction ou à établir un taux de réussite.

La révision ac77164 contient les deux images et le README. Elle ne fournit ni trace horodatée exploitable ni série d’essais indépendants. Aucun nouvel essai dynamique n’a été réalisé pour cette comparaison.

## Piste de validation défensive

Une évaluation quantitative devrait associer à chaque observation une référence temporelle indépendante, la valeur attendue et la valeur affichée. Une séquence témoin aiderait à distinguer une variation normale d’une anomalie. Les conclusions resteraient limitées au simulateur.
