
Noms des auteurs :  Eloin Bastien
Date de réalisation : 14-03-2026


## 1. Premier container

### 1.1. Hello World 
Pouvez-vous expliquer avec vos mots ce qui s'est passé suite à l'exécution de cette commande? 

Lors de la commande `docker run hello-world` le pc essaie de voir si cette image n'existe pas localement. Comme ce n'est pas le cas il va chercher l'image sur le "hub" de docker
```
user@ubuntu:~$ docker run hello-world
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
17eec7bbc9d7: Pull complete 
Digest: sha256:85404b3c53951c3ff5d40de0972b1bb21fafa2e8daa235355baf44f33db9dbdd
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/
```

### 1.2.  Observer un container


Retrouvez les informations suivantes sur le container lancé précédemment : 

```
user@ubuntu:~$ docker container ls -a
CONTAINER ID   IMAGE          COMMAND                  CREATED          STATUS                      PORTS     NAMES
7cc0b293e0a4   hello-world    "/hello"                 53 minutes ago   Exited (0) 53 minutes ago             boring_herschel
```
1. Quel est son identifiant ? 
`7cc0b293e0a4`
2. Quel est son nom ? 
`boring_herschel`
3. Quel est son état ? 
`Exited (0) 53 minutes ago`
4. Quel est le nom de son image?  Avez-vous vu au point 1.1. d''où cette image provenait?  
`Son nom est "hello-wold" et elle provient de docker hub`
5. Quelle commande le container a-t-il exécuté?
`/hello` 
6. Si vous avez installer Docker Desktop, pouvez-vous retrouver ces mêmes informations dans l'interface graphique? 

### 1.3. Les images 

```
user@ubuntu:~$ docker image ls
REPOSITORY                  TAG       IMAGE ID       CREATED         SIZE
hello-world                 latest    1b44b5a3e06a   7 months ago    10.1kB
```

1. Quelles informations voyez-vous?  Quel est le lien avec ce que vous avez observé auparavant? 
`On voit le nom du répertoire, le tag, son id, quand elle a été créée, et sa taille`
2. Comparez l'output de cette commande avec la vue correspondante de l'interface graphique.  
3. Essayez de trouver la commande qui vous permettra de supprimer cette image.  C'est une bonne idée de ne pas conserver les images non utilisées sur votre système de fichiers : même avec la mutualisation de couches, elles prennent de l'espace sur le disque! 
`docker rmi "tag ou id"`

## 2. Utiliser un container

### 2.1. Interagir avec un container

1. A quoi servent les options ```i``` et ```t```dans la commande ci-dessus? `i = interactive et t = terminal`
2. Chaque container Docker est destiné à exécuter une commande unique.  Quelle est-elle dans ce cas-ci? `bash`
3. Dans le container, quels sont les processus présents?  Et leurs PIDs? 
```
root@7cb2e6f2cc03:/# ps -A
    PID TTY          TIME CMD
      1 pts/0    00:00:00 bash
      9 pts/0    00:00:00 ps
```
4. Avec quel utilisateur êtes-vous loggé? `avec root`
```
root@7cb2e6f2cc03:/# whoami
root
```
5. Votre container a-t'il accès à Internet?  Qui est son résolveur? `Oui le résolveur a accès à internet et son résolveur est à la valeur par défaut donc dans /etc/resolv.conf`


### 2.2. Inspecter un container


1. Chaque container dispose d'une interface réseau.  Quelle est l'adresse **IP** de l'interface de votre container? 
Il faut installer ip avec `apt install -y net-tools`. Et nous pouvons voir que notre ip est `172.17.0.2`.
```
root@7cb2e6f2cc03:/# ifconfig
eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 172.17.0.2  netmask 255.255.0.0  broadcast 172.17.255.255
        ether 02:42:ac:11:00:02  txqueuelen 0  (Ethernet)
        RX packets 8169  bytes 37658852 (37.6 MB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 5456  bytes 300002 (300.0 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```
2.  Votre container a-t'il des **ports** ouverts?  Après exécution de la commande `netstat -nltpu` nous pouvons observer qu'aucun port n'est ouvert.
```
root@7cb2e6f2cc03:/# netstat -nltpu
Active Internet connections (only servers)
Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name 
```


### 2.3. Faire tourner un service dans un container



- Qu'avez-vous observé au niveau des "ports" ?  Expliquez et illustrez votre réponse avec des screenshots. 
Quand on fait `user@ubuntu:~$ docker run --name mon-serveur-web nginx`, c'est simplement le port 80/tcp donc on ne sais pas accéder au site en faisant locahost car le port 80 est ouvert dans le conteneur mais il n'est pas publié sur la machine hôte.

<img width="600" height="300" alt="Capture d&#39;écran 2026-03-14 204628" src="https://github.com/user-attachments/assets/0952ddae-e6dc-45c8-9944-cdccb5581e30" />


 Par contre lorsque qu'on fait `user@ubuntu:~$ docker run -p 80:80 --name mon-serveur-web nginx`, on peut voir le site en faisant locahost car docker publie le port 80 du conteneur sur le port 80 de la machine hôte.

<img width="600" height="300" alt="Capture d&#39;écran 2026-03-14 210023" src="https://github.com/user-attachments/assets/3e7f1f51-650e-40d2-afb4-076c73347379" />




## 3. Construire des images

### 3.1. Figer un container 
```
user@ubuntu:~$ docker container commit /mon-serveur-web \srv-web
sha256:94abf03e2a723d96792ca1e5281e90ff0bb57109fa70c6d89e112a8bf2e67a09

user@ubuntu:~$ docker image ls
REPOSITORY                  TAG       IMAGE ID       CREATED          SIZE
srv-web                     latest    94abf03e2a72   40 seconds ago   215MB
```
Ensuite arrêter le container précédent et démarrer le nouveau sur base de la nouvelle image

### 3.2. Créer une image sur base d'un Dockerfile


## Exercices récapitulatifs

Documentez ici la réalisation des exercices, via des explications et des snapshots. 
### 4.1. Démarrer un serveur Web Apache


### 4.2. Lancer un résolveur Bind dans un container Docker

1. Quelle configuration avez-vous effectuée au niveau des ports ? 
2. Qu'avez-vous observé dans la trace Wireshark qui prouve que la configuration est correcte?  Illustrez avec un screenshot de la capture. 

### 4.3. Container avec script Python