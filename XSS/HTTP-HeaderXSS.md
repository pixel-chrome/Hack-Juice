On doit modifier un header, je cherchais une faille, et sur le mail admin il y avait un onglet : 
privacy-security/last-login-ip
j'ai cherchais d'ou venait cette ip là et c'est quand on logout

quand on logout, on a une requete saveLoginIp
qui nous renvoit le user avec son ip
il fallait donc modifier le header pour y mettre 
True-Client-Ip: <iframe src="javascript:alert(`xss`)">