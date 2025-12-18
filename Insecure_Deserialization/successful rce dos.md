successful rce dos

comment pour le blocked rce dos mais au lieu de faire un boucle infinie (protégée par le site) on ecrit une expression très couteuse du style:
"orderLinesData": "/((a+)+)b/.test('aaaaaaaaaaaaaaaaaaaaaaaaaaaaa')"

avec ces 29 a, le moteur regex doit tester toutes les combinaisons possibles (ex: (aaaaaaaaaaaaaaaaaaaaaaaaaaaa)(a),(aaaaaaaaaaaaaaaaaaaaaaaaaa)(aa),(aaaaaaaaaaaaaaaaaaaaaaaaaa)(a)(a),...)
soit 2**29 combinaisons (=vrmnt bc)
dcp le serveur 'plante' et on chope le flag !
