Welcome to the OSS-TP-Framework-PHP wiki!


Question 1 : Si vous n avez mis en place aucun système pour gérer les instances de votre
classe qui vous permettra de vous connecter à la base de données, nous constatons un
problème, lequel ?

Reponse : L'adresse est liée a l'utilisateur et pourtant elle se lance independamment de celui ci en ouvrant une nouvelle connexion.


Question 2 : Donnez une solution pour éviter ce problème, puis rajouter cette fonctionnalité
à votre framework.

Reponse : Pour eviter e probleme on peut ajouter l'adresse à l'utilisateur comme etant un attribut de l'utilisateur

Question 3 : L injection de dépendance ne suffit souvent pas à elle seule à ce que nos
classes soient vraiment indépendantes. Expliquez comment vous feriez pour améliorer votre
architecture.

Reponse : créer un "container" qui charge  l'utilisateur et recupere son adresse. Une classe indépendante et à part qui permet la creation et la liaison de l'un et de l'autre.

Question 5 : Décrivez jusqu à 3 fonctionnalités supplémentaires à apporter à votre
framework.

Réponse : 

Un container qui charge une classe et ses composants
Un routage plus complets
Un systeme de "parse html" pour rendre les pages