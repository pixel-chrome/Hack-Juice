Multiples likes

intercepter la requete POST de la modification de la review, 
on l'envoie dans l'intruder, j'ai installé l'extension Turbo intruder car on peut modifier le script qui lancer une attaque + il est plus rapide que celui de base dans BurpSuite.

On met ce script dans le Turbo:
```
def queueRequests(target, wordlists):
    engine = RequestEngine(endpoint=target.endpoint,
                          concurrentConnections=50,
                          engine=Engine.THREADED)
    
    for i in range(50):
        engine.queue(target.req)

def handleResponse(req, interesting):
    table.add(req)
```
ce script envoie 50 requete identiques simultanément afin d'augmenter le compteur de like avant que le backend puisse vérifier l'id de celui qui fait cette requete comme ça pas d'erreur 403 qui nous empeche ce genre d'attaque.
On prend avantage des race conditions, un exploit qui se base sur le fait que les requete sont géré morceau par morceau et pas forcément dans le bon ordre, surtout si on fait 50 d'un coup sur un système qui n'est pas concu pour supporter ce genre de work load.

petite explication plus en detail:
queueRequests() est une fonction qui va préparer et envoyer les requetes.
engine est le 'moteur' (lol) de requetes avec: -un endpoint (-> l'url cible, dans notre cas le site d'owasp juice shop)
					-le nb de connexions simultanées (-> concurrentConnections, j'en ai mis50 un peu
					au hasard, mais c'était suffisant ici )
					-et ca met en paralelle les requetes en utilisant les threads (-> engine=Engine.THREADED)

on met 50 copies de la même requte dans une 'file d'attente' (for i in range(50): engine.queue(target.req))
target.req correspond ici à la requete POST qu'on à recup avec Burp

la fonction handleResponse permet juste de voir les reponses aux requetes qu'on a fait juste avant en les ajoutant à un tableau 
