en cherchant sur le net, j'ai touvé "Less verbose access logs using expressjs/morgan"
dans lequel il y avait un pastbin : 
https://pastebin.com/4U1V1UjU

dans lequel j'ai cherchais password et j'ai trouvé ça :

161.194.17.103 - - [27/Jan/2019:11:18:35 +0000] "GET /rest/user/change-password?current=0Y8rMnww$*9VFYE%C2%A759-!Fg1L6t&6lB&new=sjss22%@%E2%82%AC55jaJasj!.k&repeat=sjss22%@%E2%82%AC55jaJasj!.k8 HTTP/1.1" 401 39 "http://localhost:3000/" 

on peut clairement y voir le mot de passe, il suffit tout simplement de demander à chat d'écrire ça : 
0Y8rMnww$*9VFYE%C2%A759-!Fg1L6t&6lB
sans les %jsp quoi et ça donne ça : 
0Y8rMnww$*9VFYE§59-!Fg1L6t&6lB

il faut ensuite brute force le mdp avec tout les mails de l'onglet admin et c'est celui là :
J12934@juice-sh.op