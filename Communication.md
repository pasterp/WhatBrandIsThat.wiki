Dans cette parti nous allons parler du protocole de connexion entre le client (application Android en Java) et le serveur (serveur REST) 


Le format des données sera en JSON

- Après avoir reçu une requête http POST /... contenant l'image envoyé par l'application en Base 64.
- Le serveur stocke l'image et renvoie une réponse 201 Created location: /... contenant le lien des images résultants stocké en Base de Donnée.
- Envoi d'une requête GET /... avec l'URL du lien retourné précédemment par le serveur.
- Réponse du serveur contenant la date, l'id, et une liste contenant (la marque, l'adresse et le pourcentage de probabilité de la l'image).

'''200 OK
Content-type: /text/json
{date: "XX/XX/XXXX",
  id: XXXXXXXXXXX,
  [{marque: France3, adresse: http://brand/img34Faz.jpg, rate:0.82},
   {marque: France4, adresse: http://brand/img35Faz.jpg, rate:0.65},
   {marque: France2, adresse: http://brand/img33Faz.jpg, rate:0.35},
   ...]
}'''


![Communication App to Rest_Server](https://scontent-cdg2-1.xx.fbcdn.net/v/t1.15752-0/p480x480/51523831_337067196905555_8281252157110353920_n.png?_nc_cat=105&_nc_ht=scontent-cdg2-1.xx&oh=eb9f5b51ee08714a0a206e3a6ea98469&oe=5CBA3D57)

La communication du protocole est en HTTP. 
Le client envoie une image en requête pour obtenir des informations correspondant à l'identification de cette image. Le serveur renvoi les données nécessaires pour cette requête.  

Création d'une URL et appelle de la bibliothèque de communication sous-jacente donnée du SDK.
Une fois que les données reçu, elles sont analysé et renvoyé. 


Link source: 
http://osamashabrez.com/client-server-communication-android-json/