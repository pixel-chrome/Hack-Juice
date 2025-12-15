client side xss protection

creer un compte avec tout comme il faut, intercepter le packet et changer l'email avec '<iframe src="javascript:alert(`xss`)">' dans le repeater, ce qui va ajouter dans les emails une alerte avec ecrit xss.
