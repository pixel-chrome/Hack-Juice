forgotten developer backup

aller a cet url 'https://ctf.juice.cyber.epitest.eu/#/'
 essayer de telecharger le fichier 'package-lock.json.bak (possible backup oubliée par le dev
 
 impossible de l'ouvrir ca rpas le bon type (.bak) donc ajouter à l'url %00.md pour tronquer la fin de la chaine de charactere (ici l'extention et la changer par un .md (extention autorisé par le site)
 -> pb d'encodage (badrequest error: 400)
 -> on converti le %00 en URL et ça donne %25%30%30
dcp on remplace le %00.md par %25%30%30.md (ca aurait pu etre .pdf aussi)

