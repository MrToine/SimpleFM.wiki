# Avant tout
Après avoir télécharger le framework, il faut avant tout se rendre dans le fichier de configuration : **_/config/app/php_**.

Le fichier contiens plusieurs paramètre de bases:

**$debug** : permet de déterminer si le site est en production ou non. Laisser le paramètre à True lorsque vous développer votre projet.

**$index_page** : détermine la page d'accueil, si vous laissez vide, alors la page d'accueil sera *IndexController.php*

**$language** : détermine la lange utilisé (pour l'en-tête doctype)

Ensuite, il faut définir une base de données. Cela ce fait dans le fichier : **_/config/database.php_**.

Et voilà c'est tout ! Le framework est configuré ! 