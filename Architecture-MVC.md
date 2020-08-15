# MVC

le modèle : il représente les données de l'application. Il définit aussi l'interaction avec la base de données et le traitement de ces données ;
la vue : elle représente l'interface utilisateur, ce avec quoi il interagit. Elle n'effectue aucun traitement, elle se contente d'afficher les données que lui fournit le modèle. Il peut tout à fait y avoir plusieurs vues qui présentent les données d'un même modèle ;
le contrôleur : il gère l'interface entre le modèle et le client. Il va interpréter la requête de ce dernier pour lui envoyer la vue correspondante. Il effectue la synchronisation entre le modèle et les vues.


# Modele
- ClientInfo ([+](https://github.com/GauthB/Java-aout-2020/blob/master/src/model/ClientInfo.java))

`Possède les informations du client à qui nous allons envoyer notre Facture/devis.`

- Personne ([+](https://github.com/GauthB/Java-aout-2020/blob/master/src/model/Personne.java))

`Possède les informations de base des clients et de l'administrateur.`

- Administrateur ([+](https://github.com/GauthB/Java-aout-2020/blob/master/src/model/Administrateur.java))

`Cette classe n'est pas encore utilisée dans le projet mais elle a déjà été implémenter pour bien montrer l'utilité de l'héritage ou pour les améliorations dans le futur.`

- Description ([+](https://github.com/GauthB/Java-aout-2020/blob/master/src/model/Description.java))

`Possède la quantité, la description et le prix de chaque élément que nous ajoutons au document.`

- Document ([+](https://github.com/GauthB/Java-aout-2020/blob/master/src/model/Document.java))

`Cette classe prend en compte toutes les informations indispensables pour la formation du document à générer.`

- IntUtils ([+](https://github.com/GauthB/Java-aout-2020/blob/master/src/controller/IntUtils.java))

`L'interface des méthodes utiles. Ce sont des méthodes que j'utilise par moment dans différentes classes.`

- DbConnect ([+](https://github.com/GauthB/Java-aout-2020/blob/master/src/model/DbConnect.java))

`Cette classe permet la connexion à la base de données, d'effectuer toutes les requêtes ou autres pour modifier ou observer les données des clients`

# View
- Start ([+](https://github.com/GauthB/Java-aout-2020/blob/master/src/view/Start.java))

`Première vu où l'on décide de faire un devis ou facture. On peut également imprimer le listing clients`

- ClientsView ([+](https://github.com/GauthB/Java-aout-2020/blob/master/src/view/ClientsView.java))

`Vue où l'on sélectionne le client voulu ou il y a le moyenne d'ajouter un nouveau client également`

- AjoutClients ([+](https://github.com/GauthB/Java-aout-2020/blob/master/src/view/AjoutClient.java))

`Formulaire pour ajouter les coordonnées d'un client à la base de données`

- Creation ([+](https://github.com/GauthB/Java-aout-2020/blob/master/src/view/Creation.java))

`Cette vue permet d'introduire tous les produits ou la main d'oeuvre à facture (ou devis) au client.`

- Resume ([+](https://github.com/GauthB/Java-aout-2020/blob/master/src/view/Resume.java))

`Nous pouvons observer toutes les informations sur le document avant de le générer.`

# Contrôleur 

- GeneratePdf ([+](https://github.com/GauthB/Java-aout-2020/blob/master/src/controller/GeneratePdf.java))

`La classe où se trouve la méthode nécessaire pour générer le document souhaité`

- ListingClients ([+](https://github.com/GauthB/Java-aout-2020/blob/master/src/controller/ListingClients.java))

`L'endroit où se trouve la méthode pour générer un listing total avec toutes les données des clients.`

- Main ([+](https://github.com/GauthB/Java-aout-2020/blob/master/src/controller/Main.java))

`La classe de départ, celle qui lancera par la suite la view.Start.java`

- Utils ([+](https://github.com/GauthB/Java-aout-2020/blob/master/src/controller/Utils.java))

`La classe qui possède les 2 méthodes que j'utilise par moment dans différentes autres classes`

# Tests 

- TestDb ([+](https://github.com/GauthB/Java-aout-2020/blob/master/src/tests/testDb.java))

`Cette classe permet d'effectuer un test de connexion à la base de données et également faire une requête vers la db.`
