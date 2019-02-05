Dans cette parti nous allons parler du protocole de connexion entre le client (application Android en Java) et le serveur (serveur REST) 


Le format des données sera en JSON

Après avoir reçu une requête http POST /... contenant l'image envoyé par l'application en Base 64.
Le serveur stocke l'image et renvoie une réponse 201 Created location: /... contenant le lien des images résultants stocké en Base de Donnée.
Envoi d'une requête GET /... avec l'URL du lien retourné précédemment par le serveur.
Réponse du serveur contenant la date, l'id, l'url et l'adresse de l'image.

La communication du protocole est en HTTP. 
Le client envoie une image en requête pour obtenir des informations correspondant à l'identification de cette image. Le serveur renvoi les données nécessaires pour cette requête.  

Création d'une URL et appelle de la bibliothèque de communication sous-jacente donnée du SDK.
Une fois que les données reçu, elles sont analysé et renvoyé. 


Link source: 
http://osamashabrez.com/client-server-communication-android-json/