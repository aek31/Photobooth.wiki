**IL fait chaud**


### Tutorial d'installation de la partie numérique
------
| Elements nécessaires (version/modèle)   |      Rôle     | 
| :-------------------------------------  | :------------- | 
| Raspberry Pi avec carte SD 16Go      |Contient le logiciel photobooth.py|
| Pi Camera avec rallonge 1 mètre                       |Filme et prend les photos, rallonge nécessaire car le câble d'origine ne fait que 10 cm     |    
| Carte Wiring Pi                  |- Eteindre proprement le raspberry après l'appui sur le bouton poussoir |     
|                                  |- Sauvegarder l'heure et la date quand le raspberry est hors tension grâce à sa pile (intérêt : dater les photos)   |         
| Ecran de PC (Dell + réf)         |Afficher la scène et voir la photo prise pendant quelques secondes     |     
| Gros bouton rouge                |Un appui est le décompte commence      |       
| Clé USB  32Go (format Ext4)                     |Les photos sont stockées sur une clé USB (attention : il faudra un ordinateur sous linux pour pouvoir les lire)     | 
| Ordinateur sous linux            | Nécessaire pour pouvoir lire les photos de la clé USB avec toutes les photos. Si vous n'en avez pas vous pouvez acheter un second raspberry pi   | 


Méthode  :    
1° sur un table faire toute fonctionner    
2° fabriquer la boîte du photobooth
3° tout intégrer




_______
1. Installation du Raspberry Pi
* Télécharger Raspbian (système d'explitation du Raspberry Pi) sur votre PC : https://www.raspberrypi.org/downloads/raspbian/
* Copiez Raspbian sur une carte SD (attention, choisissez la procédure adaptée à votre système d'exploitation) : https://www.raspberrypi.org/documentation/installation/installing-images/README.md
* Mettre la carte SD dans le raspberry PI et relier l'écran par le câble HDMI au raspberry
* Brancher le câble d'alimentation du raspberry Pi, si tout fonctionne le système d'exploitation Raspbian démarrer à l'écran
* Suivre les étapes d'installation (si besoin cherchez un tutorial pour vous aider)
* Une fois l'installation terminée configurez le wifi pour avoir accès à internet : https://www.digikey.com/en/maker/blogs/raspberry-pi-3---how-to-connect-wi-fi-and-bluetooth
* Mettre à jour Raspbian :  
```
sudo apt-get install
sudo apt-get upgrade
```
_______
 2. Faire fonctionner la pi Camera avec sa ralonge : 
* Déclipseer vers le haut le conecteur de la pi Camera pour enlevé le câble d'origine
* Inséré le nouveau câble de 1 mètre puis clipsé vers le bas le connecteur de la pi Camera pour fixer le câble
* Déclipsé le connecteur du raspberry pi puis insérer le câble de la pi Camera
* Clipsé le connecteur du Raspberry
* Suivre le tutorial suivant pour tester que votre caméra fonctionne bien : https://projects.raspberrypi.org/en/projects/getting-started-with-picamera/4 
##### A ce stade vous avez une caméra qui fonctionne, vous êtes prêt à transformer votre raspberry en photobooth !
_______
3. Câbler un bouton poussoir au raspberry Pi :
* relier les deux broches d'un bouton poussoir aux broches suivantes du raspberry : GPIO17 (broche 11) et GND (broche 6)
_______
ATTENTION : est-ce qu'il faut télécharger le programme sous github pour être sur de toujours l'avoir ?

4. Installer la carte Witty Pi
* plugger la carte Witty Pi sur la carte Raspberry Pi
* mettre la pile CR2032 sur la carte Witty Pi
* laisser tous les cavaliers dans la position d'origine
* mettre le câble d'alimentation du raspberry sur le port micro usb de la carte Witty Pi. Désormais c'est la carte Witty Pi qui alimentera le raspberry Pi.
* cliquer sur le bouton ON/OFF de la carte Witty Pi, le raspberry va démarrer comme d'habitude sur votre évran
* ouvrir un terminal puis tapez :
```
pi@raspberrypi $ cd ~
pi@raspberrypi ~ $ wget http://www.uugear.com/repo/WittyPi2/installWittyPi.sh
pi@raspberrypi ~ $ sudo sh installWittyPi.sh
pi@raspberrypi ~ $ cd wittyPi
pi@raspberrypi ~ /wittyPi $ ls
daemon.sh init.sh syncTime.sh runScript.sh utilities.sh wittyPi wittyPi.sh
```
* Vérifiez qu'après la commande ls vous avez bien les 7 fichiers ci-dessus
* Réglez l'heure et la date sur le raspberry
* On va tranférer l'heure du raspberry pi sur la carte Wiring Pi, ouvrez un terminal et tapez :

```
pi@raspberrypi ~/wittyPi $ sudo ./wittyPi.sh 
> Tapez le chiffre 1
> Tapez le chiffre 8
```
* Eteignez le raspberry Pi par l'interface
* Appuez sur le bouton ON/OFF de la carte Wiring Pi, vérifier que l'heure et la date sont correctes à l'écran
* Câbler un bouton poussoir sur les broches Switch et GND
* Mettre photo
* Désormais vous allumerez votre raspbeery à l'aide de ce bouton


_______
5. Copiez logiciel photobooth.py :
* Python, PiCamera, Pygame et Gpiozero : bibliothèques déjà installées dans raspbian 
* Dans Github cliquez sur photobooth.py puiss faite un copier-coller de toute le code
* On va créer le fichier photobooth.py sur votre raspberry avec l'éditeur de texte nano, ouvrez un terminal 
```
pi@raspberrypi $ nano photobooth.py
> Faites un Ctrl+Shift⨥V dans le terminal => le code est copié
> Faite un Ctrl+X puis tapez sur "O" ou "Y" => votre fichier est crée
```

_______
6. Modifier le texe au moment de la prise de la photo
* Dans le code de photobooth.py trouvez la partie suivante :
```
#OVERLAY CAPTIONS AS TEXT
text = "Chic Guinguette Chic - 30 ans"
```
* Remplacez "Chic Guinguette Chic -  30 ans" par le texte que vous voulez, par exemple "Mariage Clémentine et Patrick"

_______
7. Formater la clé USB en ext4
* Pour que le programme puisse enregistrer sur votre clé USB il faut qu'elle soit au format EXT4
* Mettre le tutoriel pour formater la clé USB en ext4
_______
8. Adaptez photobooth.py à votre clé USB
* Branchez une clé USB au Raspberry Pi
* Dans le code de photobooth.py trouvez les deux parties suivantes :
```
# enregistrement de l'image
camera.capture(os.path.join('/media/pi/cle_photos/Photobooth/',variable))
```
```
# affiche pendant 5 secondes l'image
img = pygame.image.load(os.path.join('/media/pi/cle_photos/Photobooth/',variable))
``` 

* Remplacez dans ces deux parties '/media/pi/cle_photos/Photobooth/' par le chemin du répertoire de votre clé USB où vous souhaitez enregistrer vos photos

_______
9. Ecran noir
* enlever l'écran noir.jpg du code et voir le résultat pour ensuite expliquer à quoi ca sert, si ca ne sert à rien alors l'enlever du code et ne pas en parler 
* si ca sert mettre l'epxlication et copier l'écran noir du raspberry dans le github dans Photos

_______
10. Tester le programme photobooth.py 
* Dans un terminal tapez :
```
 pi@raspberrypi $ cd ~
 pi@raspberrypi ~ $ sudo python photobooth.py
 ```
 * Normalement tout fonctionne :-)

_______
11. Lancer le logciciel à chaque démarrage
* Ouvrir un terminal pour créer le fichier suivant :
```
pi@raspberrypi ~ $ sudo nano /etc/xdg/autostart/autostart_photobooth.desktop
```

* Copier-coller le texte suivant dans le fichier ouvert avec nano :
```
[Desktop Entry]
Type=Application
Name=photobooth.py
Comment=Raspberry Pi Photo Booth 
NoDisplay=false
Exec=sudo python /home/pi/photobooth.py
NotShowIn=GNOME;KDE;XFCE;
Name[en_US]= photobooth.py
```
* Enregistrez avec Ctrl+X
* Eteignez et rallumez le raspberry avec votre bouton, le programme photobooth se lancera automatiquement à chaque démarrage







* version raspbian, linux, python, bibliothèques codes, witty py soft

* Mettre lien vers le photobooth.py (explication du code ou tout dans les commentaires ?)

* dire de ne pas utiliser le même écran car on ne voit pas bien sur les côtés 

* IMPORTANT :dire qu'il faudra un ordinateur sous linux pour lire les photos stockées sur la clé USB

* Trouver une méthode, et l'expliquez, pour pouvoir lire de l'ext4 sous windows, voir par exemple : https://www.commentcamarche.net/forum/affich-13495573-lire-ext4-sous-windows



* Points d'amélioration : chargement photo par WIFI ou bloothooth, récupérer dernière photo sur son téléphone, récupérer ses photos sous Windows ou Mac os


