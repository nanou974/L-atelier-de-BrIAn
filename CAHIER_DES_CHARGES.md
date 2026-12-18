# Cahier des charges — Jeu de billes relaxant (Android)

> Version 0.1 — document de travail, issu des échanges de conception. Aucun choix technique à ce stade.

## 1. Vision

Un jeu Android **relaxant, sans pression et sans fin**. Le joueur lâche des billes qui rebondissent sur des plots fixes en produisant des notes de musique, puis tombent dans l'une des 7 cases du bas. Chaque case rapporte de la monnaie, qui sert à acheter plus de billes et des billes spéciales. L'expérience gagnée fait monter le niveau, ce qui change le thème, le tableau, la musique et les gains.

**Principes directeurs**
- Aucune pression : pas de timer, pas de défi, pas de score à battre, pas de game over.
- Aucun gain hors ligne : le jeu ne pousse jamais à revenir.
- Gratuit, sans publicité, sans achat intégré.
- Visuel minimaliste, doux, "puriste". Le son est le cœur de l'expérience.

## 2. Boucle de jeu

1. Le joueur touche le haut de l'écran : une bille est lâchée **à la position du doigt**.
2. **Délai minimum de 0,5 s** entre deux lâchers manuels, pour éviter les appuis accidentels.
3. La bille tombe, rebondit sur les plots (note de musique à chaque contact) et atterrit dans une case.
4. La case rapporte de la monnaie et de l'expérience, et joue sa propre note.
5. La monnaie permet d'acheter des billes et des améliorations. L'expérience fait monter le niveau.

**Automate**
- Achetable une fois assez de monnaie accumulée.
- Lâche une bille automatiquement **toutes les 10 s** au départ.
- Améliorable pour réduire ce délai.

## 3. Billes

- Départ : billes **blanches, toutes identiques**.
- Physique **réaliste** (gravité, rebonds, collisions bille/bille et bille/plot).
- Billes spéciales : achetables et améliorables, avec des capacités particulières (liste à définir, voir §10).
- **Disparition** : une bille totalement immobile pendant 10 s est retirée. Si une autre bille lui tombe dessus et la fait rebondir, le compteur repart.
- Pas de limite fixe du nombre de billes simultanées, sinon celle des performances de l'appareil.

## 4. Tableau

- **Un seul tableau**, en portrait uniquement.
- **Plots** : disposés en grille régulière fixe. La forme de la grille change selon le thème/niveau. Ils n'ont **aucun effet de jeu**, seulement un rôle sonore et visuel.
- **7 cases** en bas :
  - la case centrale a le gain le plus élevé ;
  - les gains décroissent vers les bords ;
  - les montants augmentent avec les niveaux.
- Le tableau n'évolue pas (pas de plots ou de cases à acheter). Seule la disposition des plots change avec les thèmes.

## 5. Niveaux et thèmes

- Le niveau dépend de l'**expérience accumulée**.
- Chaque palier de niveau peut modifier :
  - l'apparence (thème visuel) ;
  - la forme de la grille de plots ;
  - le style musical et la gamme ;
  - la valeur des cases.
- Idée de thème : un niveau "beatbox" où les plots produisent des sons percussifs vocaux.
- Un thème **"puriste"** (très épuré) est envisagé.

## 6. Son et retours visuels

**Son**
- Chaque contact bille/plot joue une note. L'ensemble doit rester **mélodieux** (gamme choisie par thème, par exemple pentatonique).
- Chaque case atteinte joue une note dont la **hauteur est proportionnelle à son montant**.
- Le style musical change avec le thème.

**Visuel** : seuls retours animés :
- le plot **grossit puis reprend sa taille** au contact d'une bille (aucun effet sur la trajectoire) ;
- la case **vibre** quand une bille y atterrit.
- Style minimaliste, non agressif, avec mode sombre et mode clair.

## 7. Économie

- **Une seule monnaie, inventée** (nom à choisir, voir §10).
- On dépense la monnaie pour : plus de billes, billes spéciales et leurs améliorations, l'automate et ses améliorations.
- Les thèmes, les sons et la valeur des cases évoluent **avec les niveaux**, ils ne s'achètent pas.
- **Courbe de prix** : chaque bille coûte un peu plus cher que la précédente. La progression doit donner une impression d'**inarrêtable**.
- **Prestige** (optionnel) : mécanique de recommencement avec un bonus permanent, à détailler plus tard.
- **Aucun gain hors ligne.**

## 8. Interface et paramètres

- **Premier lancement** : courte série d'images expliquant comment jouer.
- **Menu paramètres** :
  - volume ;
  - vibrations ;
  - mode sombre / clair ;
  - langue ;
  - statistiques ;
  - réinitialisation (reset) ;
  - **code de sauvegarde / QR code** pour transférer sa progression.
- Évolution future possible : tableau des meilleurs scores (hors périmètre initial).

## 9. Plateforme, données, modèle

- Android, **portrait uniquement** (téléphones, tablettes à confirmer).
- **Sauvegarde locale** sur l'appareil, **synchronisation par code ou QR code** (pas de compte, pas de serveur).
- 100 % gratuit, sans publicité, sans achat intégré.
- Projet **personnel**, pour se détendre : pas de publication commerciale prévue pour l'instant.

## 10. Points encore à décider

1. **Nature d'une "bille achetée"** : est-ce un stock consommable (une bille achetée = une bille lâchée) ou un nombre de billes permanent qui augmente ? Cela change l'économie. À trancher en priorité.
2. **Nom de la monnaie** : pistes : *Éclats*, *Nacres*, *Lueurs*, *Souffles*.
3. **Liste des billes spéciales** et leurs capacités (ex. plus lourde, plus rebondissante, multiplicatrice, à gain doublé…).
4. **Liste des thèmes** et seuils de niveaux (nombre de thèmes, forme de chaque grille, style musical de chacun).
5. **Prestige** : le garder ou non, et sous quelle forme.
6. **Langues** prises en charge (français et anglais ?).
7. **Tablettes** : prises en charge ou téléphones seulement ?
8. **Contenu des statistiques** (billes lâchées, monnaie totale, temps de jeu, etc.).
9. **Vibrations** : à quels événements (case atteinte seulement, ou aussi plots) ?

## 11. Hors périmètre (pour l'instant)

Publicités, achats intégrés, comptes en ligne, classements, mode photo/capture, gains hors ligne, défis ou objectifs.
