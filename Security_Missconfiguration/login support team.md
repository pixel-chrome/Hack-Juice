login support team

1ere étape aller sur le ftp et chercher le seul fichier .kdbx (keePass Password Safe, un sorte de db cryptée qui sert à stocker des mdp).
le télécharger (soit normalement soit si ca marche pas en utilisant la faille du Poison Null Byte -> %2500.md).

pour la suite on aura besoin de KeePass2, KeePassXC (qui est le portage de KeePass Password Safe depuis Windows vers Linux), et JackTheReaper qui vont nous permettre de convertir le fichier en fichier texte (lisible par JackTheReaper).
On va ensuite utiliser JackTheReaper pour lire le fichier .txt qui contient une sorte d'empreinte du mdp hasher. A cette étape on a besoin d'avoir la clef maitresse qui a permis le hashage du mdp. 
