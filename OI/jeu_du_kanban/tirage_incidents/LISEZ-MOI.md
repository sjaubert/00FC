# Tirage des incidents, Jeu du Kanban

Deux pages web autonomes qui remplacent la manipulation des dés et du paquet de cartes incident, puis rassemblent les résultats des tables en fin de séance.

Une équipe, un appareil.

---

## Contenu du dossier

| Fichier | Rôle |
|---|---|
| `index.html` | La page des équipes. Jet d'ouverture, tirage de carte, jet de gravité, progrès « Moins d'incidents » dès la semaine 2, historique, bilan de chaque semaine. |
| `synthese.html` | La page du formateur. Rassemble les bilans des tables, semaine par semaine, et les compare. |
| `index_avant_progres.html` et `synthese_avant_progres.html` | Copies des deux pages avant l'ajout des progrès. Elles fonctionnent ensemble, pas avec les nouvelles. |
| `donnees_cartes.json` | Les 80 cartes extraites de `Cartes incident.pptx`, pour référence et contrôle. Les deux pages embarquent leur propre copie de ces données. |
| `Affiche_QR_tirage_incidents.pdf` | Affiche A4 à imprimer ou à projeter, avec le QR code d'accès. |
| `qr_tirage_incidents.png` et `.svg` | Le QR code seul, à insérer dans un diaporama. Le SVG s'agrandit sans perte. |

Aucune des deux pages ne dépend d'Internet une fois chargée, ni d'un compte, ni d'un serveur. Rien n'est envoyé nulle part.

---

## Déroulement d'une séance

### Côté table

1. Chaque table scanne le QR code, saisit son nom d'équipe et démarre.
2. Au début de chaque heure, la table appuie sur **Lancer le dé**.
3. Un **1** ou un **6** déclenche un incident. Toute autre valeur : la production continue, la table passe à l'heure suivante.
4. En cas d'incident, une carte est tirée au hasard : code, atelier concerné, énoncé, table des gravités.
5. La table appuie sur **Lancer le dé de gravité**. La ligne correspondante est surlignée, les autres sont estompées. Dès la semaine 2, ce dé n'est pas toujours nécessaire : voir la section suivante.
6. L'historique de la semaine conserve chaque heure, chaque jet et chaque conséquence.
7. Après l'heure 32, la page affiche le bilan de la semaine. Le bouton **Commencer la semaine suivante** remet le compteur d'heures à 1 et conserve le nom de l'équipe, les progrès et le paquet de cartes.

### Les progrès (à partir de la semaine 2)

Un panneau **Mes progrès** apparaît en semaine 2. Il reprend la feuille Résultats, avec deux blocs : **1. Changement de série** et **2. Moins d'incidents**. Dans chaque bloc, l'équipe reporte le niveau acquis sur chacun des 5 postes : aucun, niveau 1 ou niveau 2. Les niveaux se conservent d'une semaine à l'autre. Aux heures 1 et 17, un rappel indique les points reçus et ouvre le panneau.

**Le budget de points.** Les points sont limités. La page les compte et bloque ce qui dépasse le solde.

| Moment | Points reçus | Total cumulé reçu |
|---|---|---|
| Semaine 2, heure 1 | 2 | 2 |
| Semaine 2, heure 17 | 2 | 4 |
| Semaine 3, heure 1 | 3 | 7 |
| Semaine 3, heure 17 | 3 | 10 |
| Semaine 4, heure 1 | 4 | 14 |
| Semaine 4, heure 17 | 4 | 18 |

- Un niveau 1 coûte 1 point. Un niveau 2 coûte 2 points (tableau de la diapo 92 du guide CIPE). Passer du niveau 1 au niveau 2 coûte 1 point de plus (hypothèse, voir plus bas).
- Le panneau affiche quatre cases : **points reçus**, **changement de série**, **moins d'incidents**, **disponibles**.
- Un niveau qui dépasse les points disponibles est grisé et ne peut pas être choisi. Au début de la semaine 2, avec 2 points, l'équipe peut mettre un seul poste au niveau 2, ou deux postes au niveau 1.
- **Montage, changement de série** : le niveau 1 n'existe pas (le poste est déjà à 1 h). Le bouton est grisé « déjà à 1 h ». Seul le niveau 2 est possible, à 2 points d'un coup.
- Seul le bloc « Moins d'incidents » modifie le tirage des cartes. Le bloc « Changement de série » sert à compter les points et à renseigner le bilan : la page ne simule pas le temps de changement de série.
- Les points non utilisés sont reportés au moment suivant (hypothèse, voir plus bas).
- Les points n'arrivent qu'aux heures 1 et 17 : un niveau ne peut pas être acheté avec des points qui ne sont pas encore reçus.

**Deux hypothèses que le guide ne tranche pas.** Le guide donne les points par moment (diapo 93) et le coût de chaque niveau (diapo 92). Il ne dit pas ce que coûte le passage du niveau 1 au niveau 2, ni si les points non utilisés sont reportés. La page retient le coût de la différence (1 point) et le report. Si votre pratique est différente, deux constantes se modifient au début du script de `index.html` : `COUT_NIV` (coût de chaque niveau) et la fonction `pointsGagnes` (report).

Au tirage d'une carte, la page lit le poste de la carte et le niveau de l'équipe sur ce poste :

| Niveau sur le poste | Règle du guide CIPE | Ce que fait la page |
|---|---|---|
| Aucun | Gravité tirée au dé | Dé de gravité, comme avant |
| Niveau 1 | Incident au niveau de gravité le plus faible | Première ligne de la carte appliquée d'office, **pas de dé de gravité** |
| Niveau 2 | Protégé contre l'incident | Incident sans effet, **pas de dé de gravité** |

Le premier dé reste obligatoire : le poste concerné n'est connu qu'une fois la carte tirée.

**Cartes sans poste précis.** Huit cartes ne visent pas un poste (E2, E3, E6, P23, Q14, Q27, Q28, A10). Le guide ne dit pas comment les progrès jouent sur elles. La page garde le dé de gravité et affiche « l'animateur arbitre l'effet ». Ce bandeau n'apparaît que si l'équipe a déjà un progrès.

**Verrouillage.** Les niveaux ne se modifient pas tant qu'une carte est affichée. L'équipe ne peut pas relever un niveau après avoir vu la carte. Dès qu'un dé est lancé, les niveaux des deux blocs sont engagés : les baisser demande une confirmation, réservée aux erreurs de saisie. Sans cela, une équipe pourrait déplacer ses points d'un poste à l'autre d'une heure à l'autre.

**Contrôle.** Les niveaux sont déclarés par les équipes. La page vérifie le total : elle ne laisse pas dépenser plus de points que reçus, et applique la règle du Montage. Elle ne peut pas vérifier que les niveaux déclarés sont ceux de la feuille Résultats. Le formateur compare avec la feuille Relevé des progrès. Le bilan de fin de semaine rappelle le nombre de points utilisés sur les points reçus.

**Variante sans la semaine 3.** Le guide prévoit de sauter la semaine 3 en ajoutant 2 points en semaine 2 et 4 points en semaine 4. La page ne gère pas cette variante : elle compterait toujours 2 et 4 points. Dans ce cas, le formateur arbitre à la main.

### En fin de semaine

8. À l'heure 32, la page affiche le bilan de la semaine avec son QR code. La table peut aussi le transmettre en cours de semaine avec **Transmettre le bilan de la semaine** (dans l'historique).
9. Le formateur scanne ce code avec l'appareil photo de son téléphone. La page de synthèse s'ouvre et le bilan de l'équipe pour cette semaine y est ajouté.
10. Il répète l'opération pour chaque table. Trois scans, trois équipes. Un nouveau scan de la même équipe pour la même semaine remplace le précédent.

Si un scan échoue, la table peut déplier **Le formateur n'arrive pas à scanner**, copier le code et le transmettre par message. Le formateur le colle dans le champ prévu au bas de la page de synthèse.

---

## Ce que montre la synthèse

- **Vue d'ensemble** : nombre d'équipes, heures jouées, incidents, taux d'incident, répartition par famille (Qualité, Panne, Effectifs, Appros).
- **Onglets par semaine** : chaque semaine a sa vue, puisque le compteur d'heures repart de 1.
- **Vue d'ensemble** : nombre d'équipes, heures jouées, incidents, taux d'incident, répartition par famille. À partir de la semaine 2 : incidents **évités** (niveau 2) et gravités **réduites** (niveau 1).
- **Heure par heure** : un tableau croisé, une colonne par équipe. Chaque table ayant lancé son propre dé, les incidents ne coïncident pas, et deux tables touchées par la même carte peuvent subir des gravités différentes. C'est le matériau du débriefing.
- **Détail par équipe** : pour chaque incident, l'heure, la carte, l'atelier, les dés (ou le niveau), la conséquence et l'énoncé de la carte, plus les niveaux de progrès en fin de semaine.
- **Sur toute la séance** : incidents par équipe et par semaine, avec les évités et les réduits, puis les niveaux de progrès (changement de série et moins d'incidents) par équipe et par semaine. C'est le retour sur investissement des progrès, à commenter en débriefing.

La page s'imprime proprement, les boutons disparaissent à l'impression.

---

## Options au démarrage, côté table

**Tirage sans remise** (activé par défaut)
La page simule un vrai paquet de 80 cartes. Une carte tirée ne ressort pas tant que le paquet n'est pas épuisé. Décocher pour un tirage indépendant à chaque fois.

**Afficher le commentaire animateur** (désactivé par défaut)
Chaque carte du diaporama d'origine porte un commentaire qui explique pourquoi le même incident a des conséquences différentes selon le dé. Le guide d'animation CIPE conseille de poser la question aux participants avant de donner la réponse. À laisser décoché si la table joue seule.

---

## Points techniques

**Correspondance dé et gravité.** Elle n'est pas uniforme d'une carte à l'autre. Certaines cartes découpent 1-2 / 3-4-5 / 6, d'autres 1-2-3 / 4-5 / 6, d'autres 1-2-3-4 / 5-6, et huit cartes n'ont que deux niveaux. Chaque table a été extraite dé par dé depuis les formes vectorielles du fichier `Cartes incident.pptx`, puis vérifiée contre les diapos rendues.

**Cloisonnement des équipes.** Il n'y a pas de gestion multi-équipes dans la page des tables. Chaque navigateur a son propre espace de stockage : historique, compteur d'heures et paquet de cartes sont indépendants d'un appareil à l'autre. Ne partagez pas un téléphone entre deux tables, la seconde écraserait l'historique de la première.

**Reprise après fermeture.** L'état est conservé dans le navigateur de l'appareil. Fermer l'onglet ou rafraîchir la page ne perd rien. Le bouton **Réinitialiser la séance** efface tout, y compris les progrès et les semaines précédentes. Il demande une confirmation.

**Un bilan par semaine.** Le QR code ne contient que la semaine en cours : le code d'une séance de 4 semaines ne tiendrait pas dans un QR code. Il porte aussi le numéro de semaine et les niveaux de progrès. Les bilans de l'ancien format restent lisibles : la synthèse les classe en semaine 1.

**Le QR code du bilan.** Il contient le bilan lui-même, pas un identifiant renvoyant à un serveur. Rien ne transite par le réseau et la synthèse fonctionne hors connexion. Le générateur de QR est intégré à la page. Il a été validé en comparant ses symboles à ceux d'une bibliothèque de référence, puis en les faisant relire par un décodeur.

**Modification du contenu.** Les cartes sont dans la variable `CARTES`, au début du bloc `<script>` de chaque page.

---

S. Jaubert, Pôle Formation UIMM Centre-Val de Loire
Cartes incident : Jeu du Kanban, CIPE
