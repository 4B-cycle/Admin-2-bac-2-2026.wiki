# TP3 : Sécurisation des VPS

Noms des auteurs :  Eloin Bastien
Date de réalisation : 17-03-26
## 
## 1. Mise en oeuvre de la procédure de sécurisation proposée par OVH

Dans la TODO list ci-dessous, merci d'indiquer ce qui est réalisé et de documenter les commandes que vous avez utilisées (NOTE : Attention à ne pas mettre d'informations sensibles tel que des mots de passe si votre Wiki est accessible publiquement!.  

Indiquez également soigneusement, pour chaque point, comment vous avez **validé** son implémentation. 

- [x] Mettre à jour le système d'exploitation
```
user@ubuntu:~$ sudo apt update && sudo apt upgrade -y
[sudo] Mot de passe de user : 
Atteint :1 http://fr.archive.ubuntu.com/ubuntu noble InRelease
Atteint :2 https://ppa.launchpadcontent.net/gns3/ppa/ubuntu noble InRelease    
Réception de :3 https://packages.microsoft.com/repos/code stable InRelease [3.590 B]
```


- [x] Modifier le port d'écoute SSH par défaut.  
Aller dans `/etc/ssh/sshd_config`, enlever le # de la ligne "Port 22" si il y en a un et changer le port.
Ensuite on peut vérifier si ça fonctionne en se connectant au vps en tapant la commande `ssh -p "nouveauPort" debian@IP_VPS`. Normalement en mettant le port 22 ce n'est plus censé fonctionner.

- [x] Créer un utilisateur avec des droits restreints
`sudo adduser "nomDuNouvelUtilisateur"` et pour ajouter l'utilisateur dans des groupes on tape cette commande 
`sudo usermod -aG "nomDuNouvelUtilisateur" docker,users`
- [x] Désactiver l'accès SSH de l'utilisateur ```root```
À nouveau se rendre dans `/etc/ssh/sshd_config` et mettre la ligne `PermitRootLogin ....` à `PermitRootLogin no` et enlever le # devant si il est mis pour que ce ne soit plus un commentaire.
- [x] Configurer le pare-feu : Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)

```
prof@vps-70d35d74:~$ sudo ufw status numbered
[sudo] password for prof: 
Status: active

     To                         Action      From
     --                         ------      ----
[ 1] 49444/tcp                  ALLOW IN    Anywhere                  
[ 2] 53/tcp                     ALLOW IN    Anywhere                  
[ 3] 53/udp                     ALLOW IN    Anywhere                  
[ 4] 80/tcp                     ALLOW IN    Anywhere                  
[ 5] 54321/tcp                  ALLOW IN    Anywhere                  
[ 6] 49444/tcp (v6)             ALLOW IN    Anywhere (v6)             
[ 7] 53/tcp (v6)                ALLOW IN    Anywhere (v6)             
[ 8] 53/udp (v6)                ALLOW IN    Anywhere (v6)             
[ 9] 80/tcp (v6)                ALLOW IN    Anywhere (v6)             
[10] 54321/tcp (v6)             ALLOW IN    Anywhere (v6)
```
- [x] Installer Fail2ban et le configurer pour éviter les attaques brute-force sur SSH.  Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)

```
[DEFAULT]
bantime  = 10m
findtime = 10m
maxretry = 5

[sshd]
enabled = true
port    = xxxxx
filter  = sshd
backend = systemd
logpath = /var/log/auth.log
```



## 2. Mise en place de l'authentification SSH par clé
SUR LE PC HÔTE
Il faut créer la clé ssh dans le dossier .ssh du home en faisant `ssh-keygen -t ed25519 -a 100`
La clé privée est stockée dans ~/.ssh/id_ed25519 et la clé publique dans ~/.ssh/id_ed25519.pub.
J’ai ensuite copié la clé publique vers le compte etudiant de mon VPS en l’ajoutant au fichier ~/.ssh/authorized_keys : 
```
cat ~/.ssh/id_ed25519.pub | ssh USER@IP_VPS 'mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys'
```
Cette commande crée le répertoire .ssh si nécessaire, ajoute la clé au fichier authorized_keys et applique des droits restrictifs sur le fichier.

Indiquez si cette étape est mise en place, et documentez vos commandes.  
## 3.  Prise en main du VPS
Lancer le conteneur de test `hello-world` pour vérifier si tout fonctionne `docker run --rm hello-world`
Cette commande permet de télécharger l'image officielle.

Pour déployer le site web j'ai utiliser l'image de Nginx dans `/home/etudiant/site/index.html`

L commande pour démarrer le conteneur Nginx avec le port 80 du VPS vers le port 80 du conteneur avec le dossier contenant le site.
```
docker run -d --name site-web \
  -p 80:80 \
  -v /home/etudiant/site:/usr/share/nginx/html:ro \
  nginx:alpine
```
Indiquez sur quel VPS un site web a été déployé. 

