![Découpe à fil chaud minicut 2d+](https://cncfab.renaudiltis.com/pictures-produits/minicut2d4.jpg)
# Mise en place de la machine

### 1. Mise en place du brut
Récupérer une plaque de polystyrène aux bonne dimensions : **h**340x**l**345mm(la largeur peut être supérieure à 345)

Poser la plaque dans l'axe de la machine, bien maintenue. Si nécessaire, se servir des cales imprimées en 3D.

# Mise en place du logiciel

### 1. Créer son fichier (inkscape)
Dans le logiciel Inkscape, créer son fichier aux bonnes dimensions. Faire attention que les objets préconfigurés (cercles, carrés, étoiles...) et la typographie soient bien convertis en chemins. Si ce n'est pas le cas aller dans **chemin>objet en chemin**.

Si vous plusieurs pièces sont à découper, penser à faire des liaisons entre chaque parties à l'aide de rectangles. Éviter les objets dissociés, la machine ne **coupe qu'en un trait continu**. Il faut prévoir en avance l'agencement des différentes parties afin d'optimiser la découpe. Pour cela, tracer un rectangle à cheval sur les pièces à découper. Une fois ce rectangle fait, sélectionner celui-ci et les deux formes à joindre puis appuyer sur **CTRL** + **+**.

### 2. Exporter son fichier en DXF
Une fois le fichier terminé, enregistrer ce dernier en **.dxf**. Pour cela, aller dans *enregistrer sous* sélectionner le *type* **"Table traçante ou coupante(.dxf)"**. 
Une fenêtre s'affiche **"Table traçante/coupante"**. Sélectionner en unité de base **"pt"** afin de conserver les proportions dans le logiciel *Filchaud2d*.

### 3. Ouvrir le logiciel
Ouvrir le logiciel *Fil chaud 2d*

### 4. Changer la taille du brut
Au regard de la plaque de polystyrène installée, changer les paramètres de celui-ci (en bas à gauche du brut).

### 5. Placer son tracé
Récupérer votre tracé dans l'onglet "Mes créations" en haut à gauche de l'interface.
Une fois le tracé affiché dans la fenêtre du dessus, double cliquer sur celui-ci. Le tracé est maintenant affiché dans la fenêtre du dessous.

### 6. Ajuster tracé
Avec les outils situés à gauche, redimensionner, orienter, positionner le tracé.

Si les cales en plastiques sont utilisées pour maintenir les plaques de polystyrène, penser à réajuster le dessin afin que le fil ne passe pas sur les cales.


### 7. Choisir le point d'entrée
Avec l'outil *"Modifier le point d'entrée"*, choisir le point d'entrée dans la matière. Privilégier le dessus de votre tracé afin de pouvoir vérifier au plus vite le bon positionnement dans la hauteur de votre découpe.

### 8. Vérifier le tracé de coupe
Passer dans l'onglet *"Découpe"*.
Vérifier la bonne trajectoire de coupe. Au besoin, modifier la trajectoire d'entrée ou de sortie du fil chaud afin d'éviter toute découpe malheureuse (en haut à gauche de l'interface).

### 9. Vérifier la température de chauffe
En haut à gauche, dans *Paramètres matière*, vérifier la bonne sélection du paramètre de chauffe exprimé en %.

### 10. Lancer la découpe
Appuyer sur le bouton vert situé en dessous de *Découpe*.