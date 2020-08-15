# Projet Java

# Base de données
Les tables "factures" et "descriptions" ne sont pas utilisées dans ce projet mais elles sont déjà implémentées pour les améliorations du programme.

![Base de données](https://github.com/GauthB/Java-aout-2020/blob/master/base_de_donn%C3%A9es/UML_DB.png)

***

# UML Java
## UML Complet
L'UML est conforme à 100% au projet.
J'ai créé auparavant un diagramme UML pour me faire une idée principal du projet.
Quand le projet est arrivé à la fin,  j'ai généré l'UML grâce à une extension de Eclipse.

L'extension se trouve sur `Obeo Marketplace`.
[Source](https://marcautran.developpez.com/tutoriels/eclipse/uml-designer/)
![uml all](https://github.com/GauthB/Java-aout-2020/blob/master/Images/UML/UMLall.png)

- J'ai utilisé une interface 'IntUtils' qui sont deux méthodes que j'utilise à plusieurs endroits.
- J'ai également utilisé de l'héritage. L'héritage est utilisé entre les tables administrateurs-personnes-clientsInfo.
  - Cela signifie qu'une personne est soit un client ou un administrateur. Ce qui se trouve dans Personne sont les données que l'administrateur et les clients ont en commun!
- Nous pouvons également apercevoir que toutes les variables sont en 'private' car les variables appartient à leur classe. Pour récupérer une variable ou la modifier, il faudra passer par un getter ou setter.


## UML par partie
### j'ai également décidé de mettre par partie pour que cela soit plus grand et plus clair à lire.
![controller](https://github.com/GauthB/Java-aout-2020/blob/master/Images/UML/controller.png)
![model](https://github.com/GauthB/Java-aout-2020/blob/master/Images/UML/model.png)
![test](https://github.com/GauthB/Java-aout-2020/blob/master/Images/UML/test.png)
![View](https://github.com/GauthB/Java-aout-2020/blob/master/Images/UML/view.png)