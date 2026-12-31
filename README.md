# ICSim · A / B

**Visualisation hors ligne / Offline viewer · v1.0.0**

### Français

Téléchargez [dashboard.html](dashboard.html) depuis GitHub avec **Download raw file**, puis ouvrez ce fichier dans votre navigateur. Cliquez sur **Exemple** pour réinitialiser la vue. Déplacez la séparation ou sélectionnez deux PNG de taille identique. Mesure sur toute l’image, y compris les terminaux. Un écart visuel ne démontre pas sa cause. Aucune donnée ne quitte le navigateur. Limite de 5 Mo par fichier, décimales avec point. Aucun fichier importé n’est enregistré.

### English

Download [dashboard.html](dashboard.html) as a raw file, open it locally and select **English**. Move the divider or select two equal-sized PNGs. Pixels count as changed if any RGB channel differs by more than 25. Measurement covers the whole frame including terminals. A visual difference does not establish causality. Select **Example** to reset. Files stay in memory on your device. Limit 5 MB per file. Use a decimal point.

### Tests et contributions / Tests and contributions

Node.js 22+ · `node --test test.cjs`. La version stable concerne la visualisation locale. Les essais matériels, la base distante et les dépendances externes ne sont pas certifiés. The stable release covers the local viewer only. For bug reports, include the browser version, expected result and a minimal synthetic example. Never attach credentials or private logs.

[MIT](LICENSE) · [Périmètre des droits / Rights and exclusions](RIGHTS.md)

---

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
