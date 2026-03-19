# # TP4 : Mise en place et sécurisation du DNS public


Noms des auteurs :  ELOIN Bastien, NGASSAM TCHOUPO Paule, SOMERS Victor

Date de réalisation : 19-03-26

# 1. Installation et configuration de Bind en tant que serveur autoritaire sur un VPS

Pour pouvoir disposer d'un DNS public, il faut avant tout disposer d'un **nom de domaine**.  Nous utiliserons comme domaine parent le domaine **ephec-ti.be**, et chacun de votre groupe disposera de son propre sous-domaine, nommé selon le pattern suivant : ```l[1|2]-[#groupe].ephec-ti.be```. Par exemple, le groupe 2TL1-1 disposera du nom de domaine ```l1-1.ephec-ti.be```.     
## 1.1. Préparation

### Mise en place de l'environnement de travail.  

**Organisation du VPS**

Quelle sera votre hiérarchie de répertoires?  
Nous avons créé un utilisateur non privilégié dédié au projet (projet), ajouté au groupe docker, avec une authentification par clés SSH multiples.
Notre arborescence de travail se trouve dans le répertoire `~/tp4/` de cet utilisateur. Elle est divisée en deux parties distinctes :
`~/tp4/dns-server/` : Contient toute l'infrastructure de code de notre serveur DNS.

Dockerfile : Pour la création de notre image sur mesure.

config/ : Contient le fichier de configuration principal (named.conf).

zones/ : Contient les fichiers de zone DNS (m1-6.zone).

~/tp4/tps-admin-ii-2026-2tm1-6.wiki/ : Le clone local de notre Wiki Github, permettant de rédiger et de "commiter" notre documentation (fichiers .md) directement depuis le VPS.


**Votre repository Github et son Wiki**

Quelle structure allez-vous donner au repository et au wiki ? 

Le Wiki (cloné dans tps-admin-ii-2026-2tm1-6.wiki/) est structuré par fichiers Markdown correspondant à chaque TP (ex: TP1 : Découverte et prise en main de Docker
, etc.) afin de documenter pas à pas notre avancement.

**Méthode de configuration**

Quelle procédure de gestion des configurations votre groupe a-t'il choisi ? 
### Nom de domaine 

Notre groupe est le 2TM1-6, donc notre nom de domaine est : `m1-6.ephec-ti.be.`
## 1.2. Mise en place du serveur autoritaire

### 1.2.1 Premier test du container

Qu'observez-vous comme comportement pré-défini dans ce serveur Bind?  Indiquez vos observations et vos conclusions.  

En interrogeant le serveur avec `dig @localhost www.google.com`, je reçois une réponse contenant les flags qr rd ra.

rd (Recursion Desired) : Demande au serveur de chercher la réponse.

ra (Recursion Available) : Le serveur me répond qu'il est capable de faire de la récursion.

### 1.2.2. Configuration du mode autoritaire 

- Pour chacune des trois fonctionnalités listées plus haut, quelle(s) instruction(s) permet sa mise en oeuvre? 

Interdiction de la récursion : C'est l'instruction `recursion no;`

Requêtes acceptées depuis tout l'Internet : C'est l'instruction `allow-query { any; };`

Définition du serveur en tant que maître : C'est le bloc zone "m1-6.ephec-ti.be." `type master;`

- Pourquoi interdit-on la récursion ? 

Pour empêcher que notre serveur soit utilisé par des personnes extérieures pour résoudre d'autres noms de domaine sur Internet.
- Devez-vous configurer une zone inverse pour votre sous-domaine ?  Pourquoi ?  


Reproduisez ici votre fichier ```named.conf``` ainsi que votre fichier de zone.  Indiquez également pour chacun le lien vers la version courante sur le repository.  

Faites le bilan de la validation : 
- Quelles commandes avez-vous utilisées? 

`dig @localhost www.m1-6.ephec-ti.be`
```
dig @localhost www.m1-6.ephec-ti.be

; <<>> DiG 9.18.44-1~deb12u1-Debian <<>> @localhost www.m1-6.ephec-ti.be
; (2 servers found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 704
;; flags: qr aa rd; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 1
;; WARNING: recursion requested but not available

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
; COOKIE: ac9d04a47d1f5d660100000069bc4e242c4f73b6e393850e (good)
;; QUESTION SECTION:
;www.m1-6.ephec-ti.be.		IN	A

;; ANSWER SECTION:
www.m1-6.ephec-ti.be.	86400	IN	A	91.134.137.248
```

- Quels résultats avez-vous obtenus, et quelles conclusions pouvez-vous en tirer sur le fonctionnement de votre serveur DNS ?  

Nous avons obtenu une réponse avec le statut NOERROR et la présence du flag aa (Authoritative Answer). Cela prouve que notre serveur fonctionne et se déclare bien comme l'autorité de notre zone.

- Comment avez-vous configuré les logs ? Y avez-vous bien accès ? 
## 1.2.3. Construction d'une image pour votre serveur autoritaire

- Documentez votre Dockerfile.

Notre Dockerfile permet de créer une image prête à l'emploi contenant notre configuration :

FROM internetsystemsconsortium/bind9:9.18 : Nous partons de l'image de base officielle.

Ensuite nous copions nos fichiers locaux named.conf et m1-6.zone directement à l'intérieur de l'image (dans /etc/bind/). 

- Comment avez-vous validé votre image ? 

nous avons testé la résolution avec la commande `dig @localhost www.m1-6.ephec-ti.be`
Le serveur a répondu avec un statut NOERROR, l'adresse IP correcte (91.134.137.248), et le flag aa (Authoritative Answer), prouvant que l'image intègre bien nos fichiers et fait autorité sur la zone.
## 1.3. Délégation de la zone

- Indiquez ici les deux Resource Records à transférer à la zone parente

```
m1-6    IN    NS    ns.m1-6.ephec-ti.be.
ns.m1-6 IN    A     91.134.137.126
```

- Montrez via des screenshots que la délégation fonctionne. 

<img width="746" height="465" alt="image" src="https://github.com/user-attachments/assets/57bcc15a-384a-4673-8504-9e73f7a50f24" />
 

## 1.4. Validation du serveur autoritaire

- Indiquez le screenshot avec l'état de validation Zonemaster

<img width="1209" height="745" alt="image" src="https://github.com/user-attachments/assets/43918575-5521-470f-83e5-9a3bccca4838" />


- Expliquez avec vos mots ce que signifie chaque test

Basic: Vérifie si le domaine existe et s'il a au moins un serveur de noms (NS) qui répond.

Delegation: Vérifie que les serveurs parents (ephec-ti.be) pointent bien vers nos serveurs enfants, et que nous avons une redondance suffisante (au moins deux serveurs).

Nameserver: Contrôle la configuration technique de notre serveur Bind9.

Consistency: Vérifie que tous les serveurs NS d'un même domaine donnent bien exactement les mêmes réponses.

DNSSEC : Vérifie si les signatures cryptographiques sont en place pour empêcher l'usurpation de nos requêtes DNS.


- Faites le bilan de cette validation sur votre zone : quels sont les points d'amélioration ?  Si vous pouvez les réalisez, documentez les changements réalisés et montrez bien les screenshots du test de validation Zonemaster avant et après les modifications. 

Délégation (Erreur) : Nous avons une erreur critique sur la délégation. Cela est principalement dû au fait que nous n'avons qu'un seul serveur de noms


DNSSEC (Avertissement) : Zonemaster lève un avertissement car notre zone n'est pas encore sécurisée par des clés cryptographiques.
## 1.5. Pour aller plus loin [facultatif]

Si vous avez mis en place un des bonus proposés, documentez votre travail ici. 
# 2.  Sécurisation DNSSEC

## 2.1. Génération des clés et signature de la zone

- Documentez les modifications effectuées
`inline-signing yes;` : Demande à Bind de gérer les signatures cryptographiques de manière transparente et de créer un fichier signé automatiquement.

`dnssec-policy default;` : Indique à Bind d'utiliser sa politique de sécurité par défaut (génération automatique des clés ZSK et KSK).

- Après redémarrage de votre serveur, quels changements observez-vous? 

En consultant les logs du conteneur avec `docker logs dns`, nous avons pu observer l'activation réussie du processus DNSSEC :

Chargement de la zone signée : Bind9 a chargé notre zone avec succès `zone m1-6.ephec-ti.be/IN (signed): loaded serial xxxxxxxxxx`.

Génération de la clé : Il a automatiquement créé une clé cryptographique en utilisant l'algorithme ECDSA, selon la politique de sécurité par défaut de Bind `keymgr: DNSKEY m1-6.ephec-ti.be/ECDSAP256SHA256/52918 (CSK) created for policy default`.

Publication et Activation : La clé a été immédiatement publiée et activée dans la zone `DNSKEY m1-6.ephec-ti.be... (CSK) is now active`.
## 2.2. Validation de la clé publique via la zone parente

- Documentez la procédure de création du record DS
Nous avons généré le record DS (Delegation Signer) en utilisant l'outil dnssec-dsfromkey fourni avec Bind9. Étant donné que notre configuration de zone (inline-signing) place les clés générées automatiquement dans le dossier de Bind, nous avons exécuté la commande suivante directement dans notre conteneur :
`docker exec dns sh -c "cd /var/cache/bind && dnssec-dsfromkey K*.key"`

- Reproduisez ici votre record DS. 

```
projet@vps-70d35d74:~$ docker exec dns sh -c "cd /var/cache/bind && dnssec-dsfromkey K*.key"
m1-6.ephec-ti.be. IN DS 52918 13 2 34EDFD36C43A0AAB407AB685C9D6BA19FABA5FE432E542EFC8B7A78726F0AC7C
```

## 2.3. Tester la sécurisation d'une zone DNS

 - Documentez et commentez ici les résultats obtenus en validant votre configuration avec les trois outils mentionnés. 

<img width="550" height="744" alt="image" src="https://github.com/user-attachments/assets/04cf2851-0d33-45d5-a575-695318e8291e" />

<img width="850" height="1400" alt="m1-6 ephec-ti be-2026-03-19-20_18_58-UTC" src="https://github.com/user-attachments/assets/477474d3-d86a-4e9e-a71e-19b5cdbd7094" />

DNSSEC Analyzer confirme qu'il a bien trouvé notre clé publique (DNSKEY) et que les signatures (RRSIG) pour les différents records (SOA, NSEC) sont valides. Notre serveur signe donc correctement ses réponses.

```
projet@vps-70d35d74:~$ dig @localhost www.m1-6.ephec-ti.be +dnssec

; <<>> DiG 9.18.44-1~deb12u1-Debian <<>> @localhost www.m1-6.ephec-ti.be +dnssec
; (2 servers found)
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: NOERROR, id: 46593
;; flags: qr aa rd; QUERY: 1, ANSWER: 2, AUTHORITY: 0, ADDITIONAL: 1
;; WARNING: recursion requested but not available

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags: do; udp: 1232
; COOKIE: 04f9bd1d70b0aae80100000069bc5a477aec81f594046f4a (good)
;; QUESTION SECTION:
;www.m1-6.ephec-ti.be.		IN	A

;; ANSWER SECTION:
www.m1-6.ephec-ti.be.	86400	IN	A	91.134.137.248
www.m1-6.ephec-ti.be.	86400	IN	RRSIG	A 13 4 86400 20260402123532 20260319190513 52918 m1-6.ephec-ti.be. 7biDhbJnqHCkRar0CB70c0EJR3HhV/coFO2PFqJJcwFUEgKFr27iexJL Y+w82H9XNv8+Chc/xbM2gYfAEkHtXA==

;; Query time: 4 msec
;; SERVER: ::1#53(localhost) (UDP)
;; WHEN: Thu Mar 19 20:19:19 UTC 2026
;; MSG SIZE  rcvd: 205
```

Les Signatures (RRSIG) : Dans la section ANSWER SECTION, nous voyons que notre serveur renvoie l'enregistrement A de www (notre IP 91.134.137.248), mais il l'accompagne immédiatement de son enregistrement RRSIG. C'est la signature cryptographique du record, ce qui prouve que la directive inline-signing fonctionne.
## 2.4. Configurer un résolveur pour valider le DNSSEC

- Quelle(s) instruction(s) Bind permettent de contrôler si un résolveur effectue une validation DNSSEC ou non?  

Pour qu'un résolveur valide les signatures DNSSEC, on utilise l'option dnssec-validation dans le bloc options du fichier named.conf.

Il existe trois valeurs possibles :

dnssec-validation auto; : (C'est le réglage par défaut). Le serveur utilise les clés "Trust Anchors" (ancres de confiance) intégrées par défaut dans Bind pour vérifier toute la chaîne de signatures depuis la racine (.).

dnssec-validation yes; : Active la validation, mais nécessite de configurer manuellement les clés de confiance.

dnssec-validation no; : Désactive totalement la vérification DNSSEC. Le serveur ignorera les signatures et acceptera les réponses même si elles sont falsifiées.

# Pour aller plus loin (facultatif)

Si vous avez réalisé des bonus, documentez-les ici.  


Commande pour se connecter au vps via windows
ssh -i "chemin d'acces" -p 54321 USER@IP_VPS

