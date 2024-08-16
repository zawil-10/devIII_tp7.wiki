# Quelques petites précisions  

## Encapsulation  
   
À proprement dit, l'encapsulation c'est la protection des données d'une classe pour qu'elles ne soient accessibles qu'au sein de la classe elle-même.  
On les protège en rendant les attributs de la classe privées (protégées) en utilisant les double underscores (__). Pour qu'on ait accès à ces attributs, on va utiliser les **accesseurs** et les **mutateurs**  : getters (pour récupérer) et setters (pour changer les valeurs).    
Cela va permettre de manipuler et de modifier les attributs à l'extérieur de la classe sans que ça n'affecte ceux à l'intérieur de la classe.  
C'est favorable à un code sur lequel plusieurs développeurs travaillent.   
Dans le TP 7, je l'ai mis en pratique au niveau ...

## Surcharge de méthodes  

Communément encore appelée le polymorphisme, ici il est possible d'écraser la méthode de la classe parente en la redéfinissant. Mais dans le cas du TP7, j'ai juste fait quelques surcharges d'opérations.     

## Héritage 
 
Je ne l'ai pas implémenté dans le TP 7. Je vais juste détailler ce que je sais du fonctionnement de l'héritage en programmation orientée objet.  
L'héritage permet de ne pas se répéter, donc d'avoir les mêmes propriétés que la classe parent. Il existe plusieurs niveaux d'héritage :   
1. **Héritage à un seul niveau** : cela veut dire qu'on a juste la classe enfant qui hérite directement de la classe parent.  
2. **Héritage à plusieurs niveaux** : ici, il peut s'agir d'une classe qui hérite d'une autre classe, qui elle-même a hérité à son tour d'une classe parent. Du coup, ces classes ont toutes accès aux mêmes méthodes que la classe parent.   
3. **Héritage multiple** : ici, une classe peut hériter de plusieurs autres classes à la fois.    

## lien pour le tableau Excel    

[Excel](https://ephec-my.sharepoint.com/:x:/g/personal/he202047_students_ephec_be/ERPw2QtugbFAvlYJvSe4BpkBCUGkOMv9xpBt10KUQBS_vQ?email=v.vandenschrieck%40ephec.be&e=NAvhDx&nav=MTVfe0E0MTM1OTg5LTU3NUQtNEQ0Ri1BQzg3LUYwNTM1NDE3MzUxOX0)


## lien pour la vidéo

[DEMO](https://youtu.be/P0GD5IGpuN8?si=zrHO3ebBSVf_tfeH)   

## lien pour GitHub  
pour valider cette compétence.  
  
PROJET-4_ Utiliser un gestionnaire de code source pour centraliser le code sur un repository commun

[github](https://github.com/He202120/Dev-III-Group-2TL1-7)  