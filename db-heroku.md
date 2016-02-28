# Accès à la base de données de la plateforme Heroku

## Installation du logiciel client

### Windows
Télécharger le logiciel [pgAdmin3](http://www.pgadmin.org/download/windows.php) et l'installer.


## Configuration de la base de données
0. Cliquer sur le menu **_Fichier > Ajouter un serveur..._**

0. Remplir l'onglet **_Propriétés_** avec les informations suivantes :
 - Nom : `FSCF (heroku)`
 - Hôte : `ec2-54-83-201-196.compute-1.amazonaws.com`
 - Port TCP : `5432`
 - Service : *(laisser vide)*
 - Base maintenance : `d6469v9qcgt0jl`
 - Nom utilisateur : `eamzwugpfnihrj`
 - Mot de passe : `********` *(communiqué par mail)*

0. Renseigner l'onglet **_Avancé_** avec les informations suivantes :
 - Restriction de la BD : `'d6469v9qcgt0jl'` (avec apostrophes)