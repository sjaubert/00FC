# Jeu du Kanban : diaporama d'animation, version ludique

Auteur : S. Jaubert, Pôle Formation UIMM CVDL. Adaptation pédagogique du jeu CIPE, règles inchangées.

---

## Contenu du dossier

| Fichier | Rôle |
|---|---|
| `Diaporama Kanban animation.pptx` | Le diaporama à projeter (196 diapos dont 18 masquées pour l'animateur) |
| `Calendrier commandes S1 S4.xlsx` | Le calendrier des commandes heure par heure, avec un contrôle des totaux |
| `LISEZ-MOI.md` | Ce document |

Le guide V2 existant n'est pas modifié.

---

## Ce qui change, ce qui ne change pas

**Ce qui ne change pas.** Les règles, les cadences, les stocks de départ, les points de progrès, les indicateurs, les questions du guide CIPE. Les totaux de commandes par jour et par référence sont identiques à ceux du guide.

**Ce qui change.**

- Les commandes arrivent heure par heure dès la semaine 1. Chaque diapo d'heure montre la commande du moment (ou "Pas de commande cette heure").
- Une diapo par heure et par semaine : le jeu se déroule diapo après diapo, avec les mêmes 4 gestes (dé, livraison, production, pointage).
- Une identité visuelle commune : icônes, couleurs par jour, barre de progression sur les 32 heures.
- Les explications de la partie 1 sont courtes, une idée par diapo.

| Semaine | Produits finis | Couronnes (pièces détachées) | Total des commandes |
|---|---|---|---|
| 1 | 24 | 10 | 34 |
| 2 | 23 | 8 | 31 |
| 3 | 26 | 10 | 36 |
| 4 | 30 | 7 | 37 |

---

## Comment sont comptées les ruptures de livraison

Dans le jeu, une rupture s'appelle une **croix de retard**.

- Chaque heure, pour chaque référence, on met **une croix par produit commandé et pas encore livré**.
- Une croix = un produit en retard pendant une heure.
- Le retard se compte donc en produits-heures, sans plafond.

Exemple : 2 R4 sont commandés à l'heure 5 et un seul est en stock. L'un part à l'heure 5. L'autre attend. Il reste en retard aux heures 5, 6 et 7, puis il est livré à l'heure 8. Cela fait **3 croix** pour ce seul produit.

Le **taux de service** vaut 100 % moins (croix de retard divisées par le nombre de ventes de la semaine). Le nombre de ventes est imprimé sur la feuille de suivi (34 en semaine 1).

Pourquoi le cumul peut dépasser le nombre de commandes : 5 produits restés en retard pendant 4 heures donnent 20 croix, alors que la semaine compte 34 commandes. Le taux de service peut alors tomber sous 0 %. Le guide CIPE reconnaît que c'est une simplification : l'indicateur mesure surtout la durée des retards, pas le nombre de commandes touchées.

Cette explication figure aussi dans la diapo animateur "Comment compter les croix de retard".

---

## Diapos masquées

18 diapos ne s'affichent pas en projection :

- 8 diapos **ANIMATEUR** (mode d'emploi, déroulement, ce qui change, croix de retard, dé virtuel, salle et équipes, matériel, durée). Elles portent un bandeau "ANIMATEUR · masquée".
- 8 diapos **Question** (une après l'heure 15 et une après l'heure 30, chaque semaine). La réponse est dans les notes.
- 2 diapos de conduite (enregistrement des progrès, conduite du débriefing).

Pour en afficher une : clic droit sur la miniature, puis "Afficher la diapositive". Les notes de chaque diapo contiennent les conseils d'animation.

---

## Dé virtuel

La diapo animateur "Le dé virtuel" porte le QR code de la page `sjaubert.github.io/00FC/OI/jeu_du_kanban/tirage_incidents/`. Une équipe, un appareil. Avec un seul dé papier, tout le monde subit le même tirage. Avec le dé virtuel, chaque table tire le sien. Les règles sont identiques : seuls les tirages diffèrent d'une table à l'autre.

**Progrès « Moins d'incidents ».** Dès la semaine 2, la page propose un panneau où chaque équipe reporte ses niveaux de changement de série et de moins d'incidents, poste par poste. La page compte les points reçus à chaque moment de choix (2, 3 puis 4 points, aux heures 1 et 17) et bloque tout niveau qui dépasse le solde. Au tirage d'une carte, un poste protégé (niveau 2) rend l'incident sans effet et le niveau 1 applique la première ligne de la carte. Dans les deux cas, il n'y a pas de dé de gravité. Huit cartes ne visent pas un poste précis (E2, E3, E6, P23, Q14, Q27, Q28, A10) : le guide est muet, l'animateur arbitre. Le compteur d'heures repart de 1 chaque semaine, avec un bilan par semaine. Détails dans le LISEZ-MOI de la page.

---

## Points d'attention avant la séance

1. **Le contraste de la semaine 4 disparaît.** Dans le guide, la semaine 4 était la seule à recevoir les commandes heure par heure. Maintenant, toutes les semaines suivent ce rythme. Ce sont le flux tiré et les progrès qui font la différence entre les semaines, plus le rythme des commandes.
2. **Fiches plastifiées "Prévision des ventes".** Vérifie qu'elles ne mentionnent pas une livraison groupée en début de journée.
3. **Variante financière** (environ 30 minutes de plus) : non reprise. Voir le guide CIPE.
4. **Durée** : 5 h au total, comme dans le guide. Les 8 questions sont masquées par défaut. Les afficher ajoute 5 minutes chacune.
5. **Les calculs** de la feuille Résultats (stocks, taux de service, efficience) sont ceux du guide.

---

## Modifier le calendrier

Le classeur `Calendrier commandes S1 S4.xlsx` contient une ligne par heure (4 semaines de 32 heures). Les nombres en bleu sont modifiables. L'onglet **Contrôle** compare les totaux avec ceux du guide CIPE. L'écart doit rester à 0 si tu veux conserver les mêmes ventes.

Le diaporama n'est pas relié au classeur. Si tu changes le calendrier, il faut regénérer les diapos d'heure : redemande-le à Claude avec le classeur modifié.
