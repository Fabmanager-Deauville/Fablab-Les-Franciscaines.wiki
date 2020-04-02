![Mini fraiseuse Nomad pro 883](https://www.micromark.com/Web%20Store%20Images/87334_R-1.jpg)

**!!Tout au long de l'utilisation de la machine, s'équiper de lunettes de protections et garder le capot plastique fermé dés lors que la machine est en marche!!**

# Mise en place fichier - Carbide Create

### 1. Récupérer la matière première
Récupérer une pièce de matière correspondant au besoin du projet.
Identifier les dimensions de la pièce (lxLxH)

### 2. Placer la matière première
Installer le brute sur la plateau de la machine en le fixant à ce dernier (pinces, scotch double-face).
Veiller à ce que le brute soit bien fixé et plan au martyr.

### 3. Paramétrer la matière
Lancer le logiciel Carbide Motion.
Dans l'onglet paramètres changer les données :
* Width(X) = Largeur de la pièce
* Height (Y) = Profondeur de la pièce
* (Z) = Hauteur de la pièce
* Material = Matière de la pièce
* Units = mm

Puis cliquer sur *Ok*

### 4. Importer le fichier
Se rendre dans la section *Import* et cliquer sur *Import External File*.
Parcourir les fichiers et récupérer son fichier au format **svg** ou **dxf**

### 4*bis*. Créer le fichier
À l'aide des outils du logiciel, dessiner la pièce à découper.

### 5. Exporter le fichier
Exporter le fichier au format **.Gcode**

# Mise en place de la machine

**!!Éteignez la machine!!**

### 1. Fixation du porte outil
Choisir la fraise selon l'information rentrée dans *Carbide Create*.

**!!Fermer le couvercle de la machine à partir de maintenant!!**

Installé la fraise dans le collet.

Visser l'ensemble sur le porte outil de la fraiseuse.

Veillez à laisser dépasser au maximum 5cm de la fraise. Le porte outil ne doit tenir la fraise que par sa partie "lisse" (les dents de la fraise ne doivent pas être prises dedans au risque de les abîmer)


# Mise en place logiciel - Carbide Motion

### 1. Ouvrir Carbide Motion
Lancer le logiciel Carbide Motion

### 2. Se connecter à la machine
Appuyez sur *connect to cutter* et attendre que la machine soit connectée

### 3. Initialisation
Cliquer sur *Initialise* et attendre que la machine est terminé son *homing*

### 4. Importer son fichier
Importer le fichier **.GCode** précédemment réalisé.

### 5. Réglage du zéro
Déplacez la fraise jusqu'au bord du brute.

