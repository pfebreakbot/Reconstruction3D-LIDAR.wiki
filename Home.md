Welcome to the Cartography3D-LIDAR wiki!

# Enoncé des problèmes que le projet adresse
En robotique, la détection de l’environnement physique 3D a été surtout traitée à l’aide de capteurs très perfectionnés tel que des télémètres lasers à balayage ou encore des caméras couplées à de l’infrarouge. Ces types de détection sont très chers pour les premiers et lourds en terme de traitement pour les seconds. Ils ne sont pas adaptables à tous les systèmes robotiques. En effet, le flux dense de données fourni par une caméra comporte des informations non nécessaires à la cartographie.
Le résultat fourni sur l’environnement 3D est très précis, nous donnant de nombreux détails. Nous pensons que ces solutions nous donnent trop d’informations, et qu’elles ne pourront être traitées par des systèmes embarqués sur des robot qui ont une autre fonction que la cartographie. Par exemple, une plateforme roulante de surveillance intérieure pourrait fonctionner par cartographie 3D : cette solution permettrait d’avoir une vision globale de l’endroit à surveiller, sans avoir aucun angle mort.
Nos cibles sont donc des robots qui pourraient avoir besoin de connaissance sur leur environnement 3D mais qui ne bénéficient pas de ressources en calcul et mémoire suffisantes pour accepter ces solutions de cartographie.

# Objectifs du projet
Notre objectif est de construire un système permettant d’obtenir une cartographie 3D d’un espace intérieur. Ce système sera contrôlé par l’OS robotique ROS nous permettant d’obtenir une solution modulaire et facilement implémentable sur un autre robot. Nous voulons que notre solution fasse une seule fois la détection de son espace en restant immobile.
L’idée est donc de déterminer les dimensions physiques d’un espace fixe. La précision de notre résultat dépendra du nombre de mesures que notre système prendra dans cet espace. Plus nous ferons de mesures, plus les calculs prendront de temps. Le nombre de mesure est plafonné par l’angle de pas de notre moteur bipolaire ainsi que par celui de notre servomoteur. Nous devons donc choisir des composants hardware qui nous fournirons une précision satisfaisante par rapport à l’espace que nous souhaitons cartographier.
Notre solution aura pour forme une structure fixe ressemblant a une petite tourelle capable de diriger le laser dans un espace tridimensionnel. Elle devra être stable, pour éviter les perturbations des mesures causées par les mouvements du moteur. Nous la ferons la plus petite possible pour qu’elle soit facilement implémentable sur un autre système.

# Outils
## ROS
Robot Operating System (ROS) est une collection de cadres de logiciels (Robotics middleware) pour robots, ROS fournit des services de système d'exploitation standard, telles que l'abstraction du matériel, le contrôle des périphériques de bas niveau, la mise en oeuvre de fonctionnalités couramment utilisées, la transmission de messages entre les processus, et la gestion des paquets.

## Wifi
Le Wi-Fi est déjà en place avec n'importe quel Gnu/Linux ARM. De plus, ROS fonctionne nativement sur le protocole Ethernet. Nous avons donc acheté un routeur afin d’avoir notre propre Wifi.

## RaspberryPi
Cette carte est très complète, elle nous permet de faire beaucoup de choses, aussi bien du haut que du bas niveau. De plus, la gestion du réseau est déjà implémentée par l'OS. Nous devons partir sur une RPi 2 modèle B, car ses caractéristiques sont celles qui nous conviennent le plus :
CPU: 900 MHz quadricoeur ARM Cortex-A7 (ARM v7)
Mémoire (SDRAM) : 1 Go
Nombre de ports USB 2.0: 4
Connectique réseau: port RJ45
Consommation maximale mesurée: 350 mA
Poids : 45 g

## Hardware
Concernant le moteur, nous nous sommes fixés certaines contraintes. La première a été expliquée dans la partie traitant des objectifs. Elle concerne l’angle du pas. En effet, nous voulons une précision satisfaisante lors de notre cartographie, nous devons donc avoir un angle de mesure suffisamment petit pour coller à nos objectifs. Cependant, il faut aussi que ces mesures soient faites en moins de 3 minutes, pour ne pas gêner l’utilisateur avec la durée.
La deuxième contrainte concerne le poids supporté par le moteur. Toute la structure reposera dessus, nous avons donc choisi ce matériel en fonction de son couple de maintien : il fallait qu’il soit suffisamment élevé pour supporter tous les autres composants.
Nous avons donc choisi un moteur qui correspond à ces contraintes :
Moteur 23HS41-1804S
### Moteur pas-à-pas bipolaire de taille Nema 23, 
grande précision, niveaux de vibrations et de bruits très faibles.
Angle par pas: 1,8°
Alimentation: 4,95 V
Résistance/phase: 2,75 ohms
Courant/phase: 1,8 A
Inductance/phase: 17 mH
Couple de maintien: 24 kg.cm
Connexion: 4 fils
Dimensions de l'axe: Ø8 x 20 mm
Dimensions: 57 x 57 x 105 mm
Poids: 1,25 kg

### Concernant le servomoteur, nous en avons pris un qui tourne à 180 degrés :+1 : RB-Hit-87
HS-485HB offre un couple optimal ainsi qu'une résolution et un centrage parfaits
Vitesse (sec/60o) : 0,20 (4,8 V), 0,17 (6 V)
Couple (kg-cm) : 5,2 (4,8 V), 6,4 (6 V)
Dimensions (mm) : 39,9 x 19,8 x 37,9
Poids (g) : 45
### Le régulateur abaisseur de tension est nécessaire pour l'alimentation en 5V des composants. 
Son intensité doit être supérieure au besoin total des composants. Nous avons choisi un régulateur de tension Step-Down :
D15V70F5S3
Tension d'entrée : entre 4,5 V et 24 V
Tensions de sortie sélectionnables : 5 V ou 3,3 V
7 A
Lorsque nous utilisons le moteur avec une PWM, nous générons une fréquence parasite. De plus, le moteur qui tourne génère lui-même des parasites. Pour ces deux raisons, il est souvent utile d’ajouter des condensateurs de filtrage aux bornes du moteur.

## LIDAR
Nous nous sommes mis d’accord sur 2° entre les captures. En effet, cela paraît être un bon ratio entre le temps de balayage (216s pour 120x360) et l'écart entre les points en fonction de leur distance LIDAR-objet. Si nous pouvons obtenir un écart plus faible nous le ferons, cela permettrait d’augmenter la précision des mesures, cependant il nous faut aussi respecter des contraintes de temps de 3 minutes maximum pour la totalité des mesures.

## Impression 3D
Les objets 3D peuvent être conçus par nombre de logiciels de modélisation à travers un long procédé. Ce processus de prototypage se trouve accéléré en se tournant vers le logiciel Blender. En effet, la modélisation de notre structure sera faite sous FreeCAD, mais pour vérifier que qu’elle correspond à ce que nous attendons, nous la vérifierons avec Blender.
Pour répondre à la problématique de la dissipation thermique des composants, nous avons décidé de créer notre structure de façon alvéolaire, pour permettre à la chaleur de se dissiper.