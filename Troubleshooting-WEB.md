- Nom : Tran Thi
- Prénom : Tony
- Classe : 2TL1

# Troubleshooting web
## Troubleshooting n°1:
### Outils : 
* Links : Nous permet de naviguer sur le web en mode texte et d'accéder à des contenus en ligne directement depuis la ligne de commande.
* netstat -nltp :  Elle permet d'affiché les connexions réseau, les sockets, et les ports en écoute sur un système. Elle est utile pour surveiller les activités réseau, identifier les ports en écoute, les connexions TCP actives, avec les PID et noms des programmes associés.
* Wireshark : C'est un outil de capture et d'analyse de paquets réseau. Il permet d'inspecter le trafic réseau en temps réel, de capturer des paquets pour une analyse détaillée, et de diagnostiquer les problèmes de réseau.
### Opération : 
Je commence par essayer d'accéder au site formation.lab.

![image](https://github.com/Schuuka/Troubleshooting-DNS/assets/114157618/89b6e2ac-54bc-4652-a008-b4bb2a076440)

Le site est inaccessible et on peut voir sur la trace Wireshark que le client n'a pas accès au site www.formation.lab.

![image (1)](https://github.com/Schuuka/Troubleshooting-DNS/assets/114157618/9d6f49c6-3169-4e0f-8853-de77b24af7d4)

On voit qu'il y a bien un échange mais dès que le client essaye d'appeler le serveur apache, on voit que le serveur renvoie "RST" donc n'arrive pas à atteindre le serveur.

On voit aussi que le port écouté dans le fichier ports.conf est le 80 mais a été configuré au port 8080 sur le serveur via la commande "netstat -nltp".

![image](https://github.com/Schuuka/Troubleshooting-DNS/assets/114157618/c8729d58-f057-46d6-9825-17ce4fa9163f)
![image](https://github.com/Schuuka/Troubleshooting-DNS/assets/114157618/e1e53e13-28e4-492c-adc6-5d293f40a721)

Je vais donc regarder dans le fichier apache2.conf pour modifier le port écouté en 80.

![image](https://github.com/Schuuka/Troubleshooting-DNS/assets/114157618/695276df-330a-469f-8b8c-d38d84f89e72)
![image](https://github.com/Schuuka/Troubleshooting-DNS/assets/114157618/ea6d4f47-07a8-408e-b0ad-369375667d91)

J'aurai pu aussi ajouter le port 8080 dans les ports à écouter mais je ne suis pas sûr que ce soit une bonne idée de laisser plusieurs ports sur écoute/ouvert. Le client à maintenant bien accès au site.

![image](https://github.com/Schuuka/Troubleshooting-DNS/assets/114157618/2ccff555-d971-487e-b9e7-0c539729dd8e)

Il n’y a pas de perte dans l’échange entre le serveur web et le client.

![image (2)](https://github.com/Schuuka/Troubleshooting-DNS/assets/114157618/676fa84d-af91-4f50-88f3-502111f41562)

## Troubleshooting n°2:
### Outils : 
* Links : Nous permet de naviguer sur le web en mode texte et d'accéder à des contenus en ligne directement depuis la ligne de commande.
* netstat -nltp :  Elle permet d'affiché les connexions réseau, les sockets, et les ports en écoute sur un système. Elle est utile pour surveiller les activités réseau, identifier les ports en écoute, les connexions TCP actives, avec les PID et noms des programmes associés.
* Wireshark : C'est un outil de capture et d'analyse de paquets réseau. Il permet d'inspecter le trafic réseau en temps réel, de capturer des paquets pour une analyse détaillée, et de diagnostiquer les problèmes de réseau.
* DirectoryIndex index.html : Cette directive Apache dit au serveur web de rechercher et de présenter automatiquement le fichier "index.html" lorsqu'un utilisateur accède à un répertoire sur le site, simplifiant ainsi la navigation.
### Opération : 
On commence par essayer d'accéder au site formation.lab.

![image](https://github.com/Schuuka/Troubleshooting-DNS/assets/114157618/3ec7663b-9c09-4656-a3e8-c0529e081e9c)

Le client a bien accès au site mais ce dernier renvoie un message d'erreur.

![image](https://github.com/Schuuka/Troubleshooting-DNS/assets/114157618/5c110ca2-f614-40f5-a12e-a3bc2baba6bd)

Le site renvoie un message d'erreur expliquant qu'il y aurait un potentiel problème de configuration mais il y a bien une discussion entre le client et le serveur dont aucune perte.

![image (3)](https://github.com/Schuuka/Troubleshooting-DNS/assets/114157618/3bc68ad9-3704-4fda-a76e-e8d01f3f7904)

Je vais donc vérifier si le fichier apache2.conf est bien configuré.

![image](https://github.com/Schuuka/Troubleshooting-DNS/assets/114157618/ae241751-a7ce-4c51-97c6-51d9c52f3248)

Le fichier apache2.conf est bien configuré mais il lui manquait la commande DirectoryIndex index.html qui vas indiqué à Apache d'afficher automatiquement le fichier "index.html" s'il est présent dans un répertoire demandé, et donc ainsi de page d'accueil par défaut.

![image](https://github.com/Schuuka/Troubleshooting-DNS/assets/114157618/aa9a10cc-b0ec-43c5-8a1d-3c71e66f789b)

Le client a maintenant bien accès au site.

![image](https://github.com/Schuuka/Troubleshooting-DNS/assets/114157618/01ba6003-594e-41a1-a531-d9bbe486966f)





#### Des notes pour essayer de valider les AAs:
Alors HTTP est important dans la communication web, il utilise des requêtes pour transférer des données entre le client et le serveur.
Les ressources web sont identifiées par des urls.
la version sécurisée est https qui utilise le chiffrement ssl/tls.
Les échanges HTTP suivent une structure où le client envoie une requête au serveur, qui répond ensuite avec une réponse.
Quelques exemples de fonctionnalités avancées d'un serveur web:
* Pouvoir réécrire les url pour les optimiser ou faciliter le référencement
* Les gestions de sessions utilisateurs
* La compression de données avant d'envoyer chez les clients
* Protection DDoS