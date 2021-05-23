# Qu'est-ce que SimpleFM ?
SimpleFM est un framework PHP (Infrastructure logicielle) qui permet à toute personne connaissant un minimum le langage PHP de créer un site web rapidement et simplement. En effet, le moteur est conçu de façon à ce que la plus part des choses que l'on code au départ d'un projet web soit éviter. Il est aussi prévu de façon modulaire, de façon à pouvoir y intégrer en toute simplicité, des modules (forum, actus, espace membre, etc...). Comme vous pouvez le remarquer, SimpleFM porte bien son nom !

# Génèse du projet et développement
Avant tout, il faut savoir que SimpleFM est en constante évolution, et que je suis seul développeur du projet. Concernant le framework, le projet à débuter en novembre 2019. J'en avais assez de toujours devoir réinventer la roue comme on dit. Tous les projets que j'avais codé jusqu'à présent me demander régulièrement de passer par le même cheminement de départ : Un squelette générale, une gestion MVC, une gestion de base de données, les sessions, les formulaires etc... Et c'est donc logiquement que j'ai commencé à me tourner vers des Frameworks afin d'éviter ce qui nous tues tous c'est à dire: la répétition. Au fur et à mesure de mes recherches, j'ai tester moulte système (CakePHP, Codigniter, Symfony). Mais le problème était qu'ils était soit trop usine à gaz, soit pas à mon goût. J'ai donc décider de partir de zéro et de coder mon propre moteur maison. 

# Fonctionnalités
SimpleFM est prévu pour être, comme son nom l'indique, simple. C'est pourquoi il n'y a pas autant de possibilités que d'autres Frameworks supporte. Ici, pas de système de templates, d'automatisations, ou encore de ligne de commande. Je sais que ce parti pris peut en rebuter certains, seulement j'estime à titre personnel que la programmation est un métier de passion et qu'il faut apprendre en pratiquant. De ce fait, rien est automatiser et "tout" se code. Le système s'articule autour de **modules**. Car un site web est constituer de la sorte.

par exemple, un site communautaire est constitué de modules suivants:
* espace membre
* actualités
* forum
* livre d'or
* etc...

de ce fait, lorsque vous télécharger le Framework, aucun module n'est disponible directement. 