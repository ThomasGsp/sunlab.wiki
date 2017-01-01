====== SUNLAB - Enregistrement, Authentification & Accès électronique ======

{{:projet:sunlab_door_v2:sunlab_door.png?nolink&}}

===== Description =====

__Dans ce tutoriel nous allons voir deux sujets :__

   * Service d'authentification de la porte du Sunlab.
  * Service d'enregistrement de présence au Sunlab.

Afin de suivre correctement ce tutoriel, il est nécessaire d'avoir des connaissances au moins basiques dans les domaines suivants: Linux, Programmation & électronique. Je ne vais pas rentrer dans les détails de certaines parties.

La majorité des opérations doivent être réalisés sur votre Raspberry-pi. Notamment la partie compilation des codes et programmes C qui ne fonctionneront pas s'ils sont compilés sous une architecture x68/x64 et déplacés sur ARM… Une partie des codes sources sont déjà disponibles compilés pour ARM dans le dépôt git.

==== Liste des technologies ====

  * Dév web: PHP / CSS / HTML / Javascript
  * Dév système: C
  * Hardware: Raspberry py, NFC reader
  * Base de données: MYSQL / LDAP
  * Système : Linux (debian), Apache2
  * Gestion du code: Git

==== Fonctionnement et architecture du code ====

L'intégralité du code est géré sous GIT, vous pouvez contribuer directement en effectuant des demandes de merge.

Lien du git: < à ajouter >

__Le code est divisé en quatre grande parties:__

  * Le "common", le code sert de base fonctionnelle aux trois autres.
  * La partie "door", comprenant le code spécifique pour la porte.
  * La partie "nfc", pour le nfc.
  * La partie "register" pour l'enregistrement de présence.

__Afin d'accélérer le développement, le code est basé sur plusieurs tierces parties:__

  * PHPMailer pour l'envoi des email.
  * Bootstrap pour le CSS/HTML.
  * PHP-Login pour la base php/js/mysql ( [[https://github.com/fethica/PHP-Login/tree/master/login|https://github.com/fethica/PHP-Login/tree/master/login]] ).

==== Hardware ====

  * Un raspberry pi équipé (alimentation, carte SD, boitier).
  * Un lecteur NFC compatible (type: [[https://www.amazon.fr/Lecteur-Proximit%C3%A9-125KHz-Contr%C3%B4le-S%C3%A9curit%C3%A9/dp/B00HSDOTTU/ref=sr_1_5?ie=UTF8&qid=1480970036&sr=8-5&keywords=nfc+reader|https://www.amazon.fr/Lecteur-Proximit%C3%A9-125KHz-Contr%C3%B4le-S%C3%A9curit%C3%A9/dp/B00HSDOTTU/ref=sr_1_5?ie=UTF8&qid=1480970036&sr=8-5&keywords=nfc+reader]]
  * Stepper Driver de moteur TB6600.
  * Tablette tactile (optionnel)

==== Installation et configuration ====

  * Préparer une installation propre de Raspbian sur un raspberry
  * Installer les suites de logiciels suivants avec les configurations associés

=== Stack web: apache2, php, mysql ===

<code>
#  Installation des paquets debian
apt-get install apache2 mysql-server php5 libapache2-mod-php5  php5-ldap  php5-mysql

#  VHOST apache:
vi /etc/apache2/sites-available/sunlab.conf
.... A VENIR ....

#  Configuration MYSQL:
# Se connecter à mysql, créer une base avec un utilisateur associé:
CREATE DATABASE sunlab;
CREATE USER 'sunlab'@'localhost' IDENTIFIED BY 'definir_ici_un_mot_de_passe';
GRANT ALL PRIVILEGES ON sunlab.* TO 'sunlab'@'localhost';
FLUSH PRIVILEGES;

# Le schéma de la base est disponible dans SUNLAB/DOC/DATABASE.sql
</code>

=== Déploiement: git ===

<code>
#  Installation des paquets debian
apt-get install git

#  Cloner le projet dans votre répertoire
git clone <lien du git>

# Copier le projet dans votre répertoire web
cp SUNLAB /var/www/
</code>

=== NFC ===

Pour utiliser le module nfc usb, il est nécessaire d'installer la librairie libnfc.

<code>
#  Installation des paquets debian
apt-get install dh-autoreconf  doxygen  libusb-dev libpcsclite-dev make

# Installation de la libnfc (utiliser la version 1.5 pour des raisons de compatibilités !)
git clone https://github.com/nfc-tools/libnfc.git
cd libnfc/
git checkout libnfc-1.5.0
autoreconf -vis
./configure --enable-doc
make
make install
</code>

=== Gestion IO: wiringPi ===

Ce module permet de gérer les entrés/sorties GPIO du raspberry (en C)

<code>
git clone git://git.drogon.net/wiringPi
cd wiringPi
./build
</code>

=== Code source spécifique ===

L'utilisation des commandes NFC et PIN GPIO du Raspberry-pi nécessitent des droits utilisateur élevés (root). \\ Pour des raisons de sécurité, apache n'a pas des droits suffisamment élevés pour réaliser les opérations. Il existe plusieurs possibilités pour contourner le problème: Mettre en place un SUDO sur certaines commandes ou réaliser un Wrapper en C avec des droits associés corrects.

C'est cette seconde possibilité qui est mise en place.

__Trois programmes sont concernés:__

  * <web dir>/SUNLAB/nfc/bin/getid.c
  * <web dir>/SUNLAB/door/bin/waitforce.c
  * <web dir>/SUNLAB/door/bin/opendoor.c

__Configuration opendoor.c:__

<code>
#include <stdlib.h>
#include <sys/types.h>
#include <unistd.h>
#include <stdio.h>
#include <wiringPi.h>

const int door = 4; // PIN  wiringPi pour l'ouverture de la porte
int main(void)
{
    setuid (0);

    wiringPiSetup () ;
    pinMode (door, OUTPUT) ;
    digitalWrite (door, 1) ;
    delay (3000) ;   // Temps d'ouverture de la porte
    digitalWrite (door, 0) ;
    return 0 ;
}
</code>

<code>
# Compiler le code source:
gcc -Wall -o opendoor opendoor.c -lwiringPi

# L'attribuer avec le bon user:
chown root: opendoor

# Lui donner les droits spécifique:
chmod ug+s opendoor
</code>

__Configuration waitforce.c:__

<code>
#include <stdlib.h>
#include <sys/types.h>
#include <unistd.h>
#include <stdio.h>
#include <wiringPi.h>

const int butPin = 5; // PIN  wiringPi pour le bouton manuel d'ouverture de la porte.
const int door = 4;  // PIN  wiringPi pour l'ouverture de la porte (même que pour  opendoor.c)

int main(void)
{
    setuid (0);
    wiringPiSetup () ;
    pinMode(butPin, INPUT);
    pinMode (door, OUTPUT);
    while(1)
    {
        if (digitalRead(butPin))
        {

            digitalWrite (door, 1);
            delay (3000);  // Temps d'ouverture de la porte
        }
        digitalWrite (door, 0);
        delay (200);
    }
    return 0 ;
}
</code>

<code>
#Compiler le code source:
gcc -Wall -o waitforce waitforce.c

# L'attribuer avec le bon user:
chown root: waitforce

# Lui donner les droits spécifique:
chmod ug+s waitforce
</code>

__Configuration getid.c:__

<code>
#include <stdlib.h>
#include <sys/types.h>
#include <unistd.h>
#include <stdio.h>

main ()
{
    setuid (0);
    char cmdLine[256];
    // Commande qui permet de récupérer les uid des cartes NFC.
    sprintf(cmdLine, "/usr/bin/nfc-list| egrep '(UID|PUPI)' | awk -F':' '{print $2}' | sed 's/ //g'");
    return system(cmdLine);
}
</code>

<code>
#Compiler le code source:
gcc -Wall -o getid getid.c

#L'attribuer avec le bon user:
chown root: getid

#Lui donner les droits spécifique:
chmod ug+s getid
</code>

Les programmes sont maintenant habilités à s'exécuter en root avec un utilisateur classique.

