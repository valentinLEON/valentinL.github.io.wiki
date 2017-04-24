# Application CERM
## Solutions de développement
Une application cross-platform, en opposition à une application native, est une application qui une fois développée est capable de s’exécuter sur plusieurs plates-formes comme Android, iOS, ou encore Windows Phone. Dans l'idéal, on ne développe qu'une seule fois et on exécute partout. Ce qui n'est pas tout à fait vrai, on mutualise une grande partie du code mais jamais la totalité. Les applications cross-platform sont généralement développées à l’aide des technologies web, à savoir le HTML, le CSS et le JavaScript, notamment le nouveau venu : Progressive Web App (PWA).
Donnons quelques exemples de Frameworks mobiles :
* Ionic
* Xamarin
* Sencha
* Cordova
* Titanium

Pour notre application CV, nous avons dû faire une étude et choisir quel est le meilleur choix.

## Explication du choix technologique
Notre choix technologique s'est porté sur une application CV de type PWA et ceci pour plusieurs raisons.
Les PWA permettent de créer via une site web, une application pouvant être visualisée sur les différents types de plateformes mobiles, tels qu'Android, iOS et Windows Phone, en ayant un temps de développement plus rapide.

A défaut d'une technologie plus portée sur le cross-platform, telle que Ionic par exemple, une application PWA a besoin d'un design, étant en premier lieu un site web.
Comme un CV est de nos jours plus priorisé si son design est original, l'option de réaliser cette application en PWA correspond tout à fait, car elle ne demande pas beaucoup de temps à être développée et est en parfaite adéquation contrairement autres choix, car plus léger.

## Point(s) technique(s) approfondi(s) niveau développement
### Materialize
Au cours du développement de l'application, nous avons pu aborder l'apprentissage de nouvelles librairies, telle que Materialize, en customisant leur API, par exemple.

### JQuery
L'approfondissement de librairie de javascript JQuery, permettant de réaliser le dynamisme de l'application.
Notamment toute la partie de génération des card view et des informations personnelles de chaque développeur.

### Mail pour la partie contact
Pour la partie contact, nous avons décidé de partir sur une librairie existante gérant l'envoi de mail, plutôt que de partir sur le simple mailTo, redirigeant vers Outlook.

### LocalStorage
Pour réaliser le double CV, nous avons opté sur la notion de LocalStorage, qui permet de stocker en local, partant du principe de clé/valeur, afin de pouvoir jongler entre le profil d'un développeur ou d'un autre.

## Liens utiles pour l'application
* Lien vers la conception de l'application : https://github.com/valentinLEON/valentinLEON.github.io/blob/master/CONCEPTION/CERM_Conception_Orlandini_Leon.pdf
* Lien direct vers l'application : https://valentinleon.github.io
* Lien vers le code l'application : https://github.com/valentinLEON/valentinLEON.github.io
