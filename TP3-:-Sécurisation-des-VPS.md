# TP3 : Sécurisation des VPS

Noms des auteurs :  Eloin Bastien
Date de réalisation : 17-03-26
## 
## 1. Mise en oeuvre de la procédure de sécurisation proposée par OVH

Dans la TODO list ci-dessous, merci d'indiquer ce qui est réalisé et de documenter les commandes que vous avez utilisées (NOTE : Attention à ne pas mettre d'informations sensibles tel que des mots de passe si votre Wiki est accessible publiquement!.  

Indiquez également soigneusement, pour chaque point, comment vous avez **validé** son implémentation. 

- [ ] Mettre à jour le système d'exploitation
```
user@ubuntu:~$ sudo apt update && sudo apt upgrade -y
[sudo] Mot de passe de user : 
Atteint :1 http://fr.archive.ubuntu.com/ubuntu noble InRelease
Atteint :2 https://ppa.launchpadcontent.net/gns3/ppa/ubuntu noble InRelease    
Réception de :3 https://packages.microsoft.com/repos/code stable InRelease [3.590 B]
```


- [ ] Modifier le port d'écoute SSH par défaut.  
Aller dans `/etc/ssh/sshd_config`, enlever le # de la ligne "Port 22" si il y en a un et changer le port.
Ensuite on peut vérifier si ça fonctionne en se connectant au vps en tapant la commande `ssh -p "nouveauPort" debian@IP_VPS`

- [ ] Créer un utilisateur avec des droits restreints
`sudo adduser "nomDuNouvelUtilisateur"` et pour ajouter l'utilisateur dans des groupes on tape cette commande 
`sudo usermod -aG "nomDuNouvelUtilisateur" docker,users`
- [ ] Désactiver l'accès SSH de l'utilisateur ```root```
À nouveau se rendre dans `/etc/ssh/sshd_config` et mettre la ligne `PermitRootLogin ....` à `PermitRootLogin no` et enlever le # devant si il est mis pour que ce ne soit plus un commentaire.
- [ ] Configurer le pare-feu : Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)
- [ ] Installer Fail2ban et le configurer pour éviter les attaques brute-force sur SSH.  Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)


## 2. Mise en place de l'authentification SSH par clé

Indiquez si cette étape est mise en place, et documentez vos commandes.  
## 3.  Prise en main du VPS

Indiquez sur quel VPS un site web a été déployé. 

