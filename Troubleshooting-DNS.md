- Nom : Tran Thi
- Prénom : Tony
- Classe : 2TL1

# Troubleshooting DNS

## Troubleshooting n°1:
### Outils : 
* Ping : Vérifie la connectivité réseau en envoyant des paquets à une adresse IP ou URL pour évaluer la réponse de l'hôte distant.
* Dig : Interroge un serveur DNS pour vérifier son bon fonctionnement en utilisant une URL spécifiée en paramètre.
### Opération :
Tout d'abord j'essaye de ping "www.google.com" pour vérifier le fonctionnement du revolver:

![image](https://github.com/Schuuka/Troubleshooting-DNS/assets/114157618/0478f21e-cd9d-4226-b40c-d16e8d8fb4ab)

Je peux constater que ça ne fonctionne pas comme prévu.

Lors du ping vers google.com je remarque aucune trace d'affiché vers le résolveur:

![image](https://github.com/Schuuka/Troubleshooting-DNS/assets/114157618/24a6e1d3-dd2c-4fe2-92ff-53c424d02a14)

J'essaye maintenant un dig en précisant l'ip du résolveur pour avoir une réponse pour "www.google.com". Et je vois que le résolveur fonctionne bien :

![image](https://github.com/Schuuka/Troubleshooting-DNS/assets/114157618/a692aa66-f0f4-41ef-80fd-a56264a0a34c)

Donc on voit que le problème se trouve dans le DHCP et que j'ai besoin de rajouter une option domain-name-servers 192.168.0.1 pour indiquer l'ip du résolveur par défaut.

![image](https://github.com/Schuuka/Troubleshooting-DNS/assets/114157618/950a0fd6-dff2-487d-ad8e-0fb0ba8188d4)

Après avoir relancé le serveur DHCP on peut enfin ping "www.google.com" depuis le client sans problème : 

![image](https://github.com/Schuuka/Troubleshooting-DNS/assets/114157618/a90812f8-4dd7-4d18-ace3-a26ec8f81047)

### Explication : 
Wireshark est utilisé pour vérifier si le serveur DHCP transmet toutes les informations nécessaires lorsqu'un client demande une adresse IP, notamment l’IP du serveur DNS. Après avoir capturé les données avec Wireshark lors d'une nouvelle demande d'IP, il est constaté que le serveur DHCP ne transmet aucune information concernant le DNS.

## Troubleshooting n°2:
### Outils : 
* Ping : Vérifie la connectivité réseau en envoyant des paquets à une adresse IP ou URL pour évaluer la réponse de l'hôte distant.
* Dig : Interroge un serveur DNS pour vérifier son bon fonctionnement en utilisant une URL spécifiée en paramètre.
* nslookup : Récupère l'IP d'un site à partir d'une URL et vice-versa, permettant de vérifier la résolution DNS pour trouver l'adresse IP associée à un nom de domaine.
* find : Localise fichiers et répertoires dans un système de fichiers selon des critères comme le nom, la taille, et la date de modification, simplifiant la gestion des fichiers.
### Opération :
Tout d'abord, j'essaye de faire un ping et on constate aucun soucis.

![image](https://github.com/Schuuka/Troubleshooting-DNS/assets/114157618/07ed8a0a-742c-4ce6-a953-e619b713954e)

Mais lorsque j'essaye de faire un ping vers "www.formation.lab", je remarque que ça ne passe pas et qu'il n'y a aucune requête DNS s'affichant dans la capture wireshark. Mais on voit quand meme que la requête arrive bien jusqu'au resolver : 

![image](https://github.com/Schuuka/Troubleshooting-DNS/assets/114157618/3399edac-0a68-47bc-94e8-cf57809f611a)

On peut voir aussi qu'avec la commande "nslookup www.formation.lab" que le serveur  DNS ne répond pas avec l'adresse IP du server www de l'intranet, le problème vient donc du resolver.

![image](https://github.com/Schuuka/Troubleshooting-DNS/assets/114157618/ffe24714-ffca-475e-9d4f-d2344662e6eb)

En regardant dans le named.conf du résolveur on remarque qu'il n'y a aucune zone qui forward les requêtes vers le formation.lab.

![image](https://github.com/Schuuka/Troubleshooting-DNS/assets/114157618/cfb79ccf-0b43-4b00-8571-41094691066c)

Je rajoute donc un bout de code qui ajoute la zone forward et la zone reverse dans le named.conf du résolveur.

![image](https://github.com/Schuuka/Troubleshooting-DNS/assets/114157618/2b53ab58-1e1a-462c-9617-427ca45c9283)

Après avoir ajouté cela, nous pouvons voir qu'un ping vers "www.formation.lab" fonctionne maintenant : 

![image](https://github.com/Schuuka/Troubleshooting-DNS/assets/114157618/a3090fdf-c5c7-4670-a14f-dcfeb123cb77)

Et que la zone reverse fonctionne elle aussi en utilisant un nslookup : 

![image](https://github.com/Schuuka/Troubleshooting-DNS/assets/114157618/b3479648-a40f-46d6-9576-1ab5d31dd9e0)

## Troubleshooting n°3:
### Outils : 
* Ping : Vérifie la connectivité réseau en envoyant des paquets à une adresse IP ou URL pour évaluer la réponse de l'hôte distant.
* nslookup : Récupère l'IP d'un site à partir d'une URL et vice-versa, permettant de vérifier la résolution DNS pour trouver l'adresse IP associée à un nom de domaine.
* find : Localise fichiers et répertoires dans un système de fichiers selon des critères comme le nom, la taille, et la date de modification, simplifiant la gestion des fichiers.
### Opération :
Pour commencer, le petit ping pour regarder si le résolveur fonctionne et l'on peut voir que la requête fonctionne.

![image](https://github.com/Schuuka/Troubleshooting-DNS/assets/114157618/1eae91e0-37d3-4918-866e-b225f47ed3b3)

Un nslookup de l'ip 192.168.0.4 nous renvoie bien le nom de domaine correspondant donc la zone reverse du SOA fonctionne.

![image](https://github.com/Schuuka/Troubleshooting-DNS/assets/114157618/96e42b8a-c097-4c75-820d-ed2cd408f4ff)

Lors du ping vers "www.formation.lab" on peut bien observer la requête du résolveur au serveur SOA via la trace wireshark mais on ne reçoit pas de réponse correcte. Le problème se trouve donc dans la zone forward du SOA.

![image](https://github.com/Schuuka/Troubleshooting-DNS/assets/114157618/0a366aa2-7e9e-44a3-a7f5-f8c29e142e62)

Dans le named.conf du SOA je peux voir que la zone forward a l'air d'être bien configurée.

![image](https://github.com/Schuuka/Troubleshooting-DNS/assets/114157618/61352f92-8c6a-4a6a-b203-22109bad09dd)

Mais allons voir alors dans le fichier zone forward et regardons ces 2 erreurs. Il manque des points après les "soa.formation.lab"

![image](https://github.com/Schuuka/Troubleshooting-DNS/assets/114157618/5c09e8e2-73a1-42e1-8d13-4307d4dd2079)

Après rectification : 

![image](https://github.com/Schuuka/Troubleshooting-DNS/assets/114157618/f0676ea7-10b8-4089-bd10-9993f5b0703f)

Je peux maintenant constater que avec un ping la requête DNS fonctionne bien.

![image](https://github.com/Schuuka/Troubleshooting-DNS/assets/114157618/d2715383-41d7-4aaa-ad7e-ce0a50504063)



#### Des notes pour essayer de valider les AAs:

TCP assure une communication fiable et orientée connexion, garantissant la livraison des données dans l'ordre. À l'inverse, UDP est un protocole sans connexion privilégiant la vitesse, offrant une communication plus rapide mais moins fiable. Les différences se trouvent dans le contrôle de flux, la fiabilité et la gestion des erreurs, TCP favorisant la stabilité tandis qu'UDP privilégie la vitesse.
C'est pour cela notamment qu'on utilise TCP dans les transferts de fichiers comme les mails ou les sites web, à l'inverse UDP excelle dans le streaming vidéo et les jeux vidéo.