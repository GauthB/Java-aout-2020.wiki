# Tests Unitaires: https://github.com/GauthB/Java-aout-2020/tree/master/src/tests

## Test 1 - testConnection
Je fais appel à la méthode qui permet de se connecter à la base de données.
C'est la méthode la plus importante du projet car si elle ne fonctionne pas, je ne serai jamais me connecter et récupérer les informations nécessaire pour le bon fonctionnement du programme.

## Test 2 - testRequete
J'effectue une requête SQL pour vérifier si la base de données est vide.
Si c'est la première utilisation, cela est normal que le test indique "La base de données est vide" mais si le test indique cela après plusieurs utilisations, cela veut dire qu'il y a sans doute un problème dans la requête SQL.