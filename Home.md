# I-Introduction:
L'objectif consiste en l'application de l'intégration continue sur un projet choisi parmi ceux qui ont été développés précédemment.

# II-Environnement et outils de travail:
### VM :
(OS:ubuntu,eclipse,jdk8,projet java/Maven);
### Travis CI:
est un logiciel libre d'intégration continue,fournit un service en ligne permettant la compilation, le test et le déploiement des codes sources , notamment ceux en lien avec le service d'hébergement GitHub
### Heroku:
 est une plate-forme hébergée sur le cloud en tant que service(Paas), permettant le déploiement des applications et  supporte plusieurs langages de programmation.

# III-Implémentation:
pour procéder à la mise en ouvre de l'intégration continue , j'ai choisi un projet qui a développé en java, et qui permet de générer des enveloppes (Bounding Box,Enveloppe convexe,min Bounding Box...) d'un nuage de point en entrée, et en vue de simplifier le code source j'ai utiliser une partie de ce projet (j'essaye de me concentrer sur la CI).

1- Création d'un dépôt nommé elhadi au niveau de github (dépôt public--ehbouchaour/elhadi);

2- Copier et envoyer le code source (elhadi) à github

### Pour accéder au projet sur GitHub :chercher ### ehbouchaour/elhadi ou **https://github.com/ehbouchaour/elhadi**

3- Accéder au site de Travis CI https://travis-ci.org/ pour autoriser Travis CI à interagir avec le compte GitHub, ensuite choisir le code sur lequel on veut travailler (add New repository (+) et switch on devant l'application concernée).

4- Création de fichier de configuration .travis.yml dans la racine du dépôt,ce fichier spécifie le langage de programmation utilisé, l'environnement de construction et de test souhaité... et sera utilisé par travis pour exécuter ce qui a été demandé.

### Pour accéder au projet sur Travis: le lien https://travis-ci.org/ehbouchaour/elhadi

5- Aprés création du ficher .travis.yml, on fait un push au github, cela va déclencher la construction du pipeline par **travis** (**Compile**, **Test** ,**Package** et **Verify**) , le **déploiement** automatique sera effectué dans **Heroku**     

6- On doit aussi configurer Heroku pour déployer automatiquement notre application, j'ai choisi le même compte Github pour accéder à Heroku, création d'une nouvelle application (ex:même nom que celle dans le dépôt), ensuite connecter à github (ehbouchaour/elhadi) et activation de déploiement automatique.

![](https://github.com/ehbouchaour/elhadi/blob/master/photoci/herokuconfig.png)

**Nb:** ici le **déploiement** est **conditionnel** on indique à **Heroku** de procéder au déploiement aprés que **travis** termine son traitement.(si travis échoue heroku ne fait pas le déploiement). et en plus dans la brache Master (indiqué aussi dans le fichier .travis.yml) (l'application nommée elhadi).

pour le déploiement j'ai déployé deux application en même temps (la première est configurée a partir du site Heroku comme indiqué ci_dessus et la deuxième c'est à travers la configuration de .travis.yml (l'application nommée quiet-journey-55112) en fait c'est heroku qui l'a donnée le nom (la commande **heroku create** ensuite la commande **heroku auth:token** pour secure api-key).

![](https://github.com/ehbouchaour/elhadi/blob/master/photoci/Heroku%20deploiement.png)
![](https://github.com/ehbouchaour/elhadi/blob/master/photoci/Heroku%20deploiement2.png)




### Construction du Pipeline
![](https://github.com/ehbouchaour/elhadi/blob/master/photoci/Pipelinebuild.png)
 