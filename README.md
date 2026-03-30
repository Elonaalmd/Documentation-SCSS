# Documentation CSS Avancé - Elona Almeida

## Introduction

*Afin de simplifier vos projets CSS, je vais vous expliquez le CSS avancé.*
*Pour cela nous allons voir différentes thématiques :*

  - Informations/contexte, donc qu'est-ce que le SCSS ? , pourquoi l'utiliser ? ;
  - La méthodes BEM ;
  - Qu'est-ce qu'un préprocesseur ? ; 
  - Les multi-fichiers ;
  - La syntaxe SCSS ;
  - Les variables ;
  - Les mixins ;
  - Les collections - List & Map ;
  - Les boucles ;
  - Les fonctions ;
  - Et l'architecture ;
  - Et enfin, l'installation


## L'explication

### Information/Contexte

Avant de commencer à apprendre le CSS avancé, il faut d'abord savoir pourquoi vouloir l'utiliser et qu'est-ce que c'est. Le SCSS est une forme de CSS qui d'un côté visuel sur le site ne changera absolument rien et qui sera même convertie en CSS grâce à l'installation et le nommage des fichiers, mais nous verrons cela un peu plus tard.

Mais alors, si cela n'apporte rien pour les utilisateurs pourquoi s'embêter à utiliser autre chose ? Tout simplement car cela aide et facilite la création de site pour vous les développeurs. 

En fonction de la taille du projet/site que vous devrez potentiellement coder un jour, le CSS peut rapidement devenir complet et illisible pour vous. Pour vous schématiser cela. Si nous prenons un graphe, la difficulté du CSS dans le temps va se compléxifié, tandis qu'avec le SCSS, celle-ci possèdera déjà un niveau de compléxité au début, mais une fois la mise en place faites et que vous avez bien saisie comment il fonctionne et le principe alors la difficulté restera la même du début à la fin de votre projet. 

---

### La méthode BEM

Qu'est-ce que la méthode BEM ? La méthode BEM est une méthode de nommage dans votre code. 

Comme vous le savez déjà, le nommage de vos balises est très important surtout si vous travaillez à plusieurs sur un projet. Mais il peut parfois être délicat de savoir, de trouver comment on va nommer une class à l'avance. 

#### Exemple : 

> Nous devons nommer une class pour le main Header, on la nommera donc par exemple : "main_Header" 

Si cela n'est pas assez parlant, voici un exemple en image : 

![Exemple de nommage BEM](assets/Images/BEM.png)

Comme vous pouvez le voir sur la capture d'écran, le nommage des classes est beaucoup plus précis et d'un coup d'oeil quelqu'un qui est extérieur au projet et qui doit venir passer derrière vous. 

---

### Qu'est-ce qu'un préprocesseur ?

Un préprocesseur c'est un peu comme un AppStore sur Apple ou PlayStore sur Androïd. Il va y avoir pleins "d'applications différents que nous pourront installer afin de les utiliser. Et pour notre cas ce sera SASS.

---

### Les multi-fichiers

Vous verrez que le SCSS est un énorme avantage pour les multi-fichiers. 

En effet, vous pourriez utiliser différents fichiers pour créer votre CSS, et mieux vous repérez dans votre code, mais cela est une fausse bonne idée. Je m'explique, si vous avez imaginons 10 fichiers CSS pour votre site internet, cela va alourdir votre projet et quelqu'un qui voudra se rendre sur votre site mettra beaucoup de temps à se charger car le serveur devra charger les 10 fichiers CSS.

Et c'est là que le SCSS devient un grand avantage. Comme celui-ci sera obligatoirement converti en CSS pour aller sur le navigateur, vous pouvez de votre côté avoir autant de fichiers de code que vous souhaitez et faire en sorte qu'il soit converti dans un seul ou deux fichiers CSS. Et donc ainsi, vous aurez un plan de travail plus simple pour vous, mais qui ne viendra pas dégrader la capacité de chargement de votre site. 

---

### La syntaxe SCSS 

Alors, comment écrire en SCSS ? Est-ce qu'il faut réapprendre un autre langage ? 

Pas du tout, oui certaines syntaxes vont changer comme les variables par exemple que nous verrons juste après. Mais pour la majorité du code il s'écrira de la même façon que le CSS. Mais alors à part les multi-fichiers, en quoi cela est utile ? 

Il est utile pour le ciblages des balises car avec le SCSS vous allez pouvoir cibler comme en HTML

⚠️ Les captures d'écran viennent de mon projet Burger King ⚠️

### HTML : 

![Exemple de code HTML](assets/Images/HTML.png)

### CSS : 

![Exemple de code CSS](assets/Images/CSS.png)

### SCSS : 
![Exemple de code SCSS](assets/Images/SCSS.png)

Comme vous pouvez le voir sur les images, le SCSS a bien le même fonctionnement que l'HTML. 

---

### Les variables

Les variables sont un autre avantage du SCSS mais attention cela ne veut pas dire qu'il ne faut plus utilisé les variables CSS, car il y a un cas où vous verrez qu'elles nous seront encore utiles. 

En CSS pour déclarer une variable vous devez d'abord mettre :root. Alors qu'en SCSS pour le faire il vous suffira d'écrire $NomVariable. 

Le 1er de ses avantages est donc sa déclaration. 

Le 2e qui n'est pas le plus important, car sur des petits projets vous ne vous en rendrez pas compte mais sur des gros projets oui. Les variables SCSS sont plus puissante. 

Mais du coup, pourquoi avoir besoin encore des variable CSS ?
Pour mieux vous expliquez, je vais le faire en l'illustrant avec un exemple.

#### Exemple : 

> Comme vous le savez certains ne peuvent se passer du mode sombre sur les sites/applications pendant que d'autres n'y porte pas d'attention. Il est donc bien de laisser le choix aux utilisateurs de laisser le site en normal, ou d'activer le mode sombre. 
> 
> Et c'est là qu'intervient l'un des inconvénients des variables SCSS et que les variables CSS nous seront toujours utile. Les variables SCSS ne resteront pas en mémoire dans le navigateur, je m'explique pour pouvoir passer du mode sombre au mode clair, la variable qui permet ce changement doit rester en mémoire pour faire le changement. Et donc comme les variables SCSS ne reste pas en mémoire, le mode sombre/clair ne fonctionnera pas. Tandis qu'avec les variables CSS nous pourront l'activer sans problème. 


⚠️ Ce ne sont malheureusement pas les mêmes projets mais voici la différence entre la déclaration de variable en CSS et en SCSS. ⚠️

### CSS

![Exemple de variables CSS](assets/Images/variableCSS.png)

### SCSS 

![Exemple de variable CSS](assets/Images/variableSCSS.png)


---

### Les mixins

En CSS, vous allez être souvent amener à devoir réecrire un bon nombre fois la même ligne de code. 

#### Exemple : 

> border-radius : 5px

Et cela peut rapidement devenir embêtant surtout si finalement vous vous retrouvez à devoir changer le nombre de pixel pour ce radius. Alors c'est là que rentre en jeu les mixins. 

Les mixins est un fichier que vous allez créer et où dedans vous allez pouvoir coder, toutes les informations, lignes de code qui viennent se répéter plusieurs fois dans votre code.

### Exemple : 

⚠️ Les captures d'écran viennent d'un exercice de cours⚠️

![Exemple de code SCSS](assets/Images/mixins.png)

Sur l'expemple vous pouvez également voir comment nosu faisons pour les créer et un exemple de variable avec le background. Et pour pouvoir les utiliser dans un autre fichier voici comment faire : 

![Exemple de code SCSS](assets/Images/importation.png)

Là il y a écrit abstracts car c'est le dossier où se trouve les mixins, mais nous verrons ça dans l'architecture. 

Attention à toujours écrire les mixins au début afin de pouvoir écraser leurs données s'il y a une données communes qui change pour l'un des composants.

---

### Les collections - List & Map

Les list & Map, vont venir palier un autre problème auquel nous pouvons faire face, car oui il y a beaucoup de répetition dans la stylisation d'un site. Mais il y a également des éléments qui ne vont pas avoir la même que d'autres. 

Les list & Map vont alors nous permettre de créer des "variables" avec différents paramètres. 

#### Exemple Map : 

```
$couleurs: (
  'primaire': #3498db,
  'secondaire': #2ecc71,
  'danger': #e74c3c,
)
```

Et quand nous allons vouloir appeller par exemple la couleur primaire nous allons écrire : 

```
$c: map-get($couleurs, 'primaire');
```

#### Exemple List : 

```
$tailles: 8px, 16px, 24px, 32px;
```

```
$premiere: nth($tailles, 1); 
$longueur: length($tailles);
```

Dans un seul projet, vous pouvez décider d'utiliser soit Map soit List, il n'y a pas besoin d'utiliser les deux. 

---

### Les boucles 

Bien que là nous sommes en CSS, les boucles vont s'écrire de la même façon que vous le faites en Python, elle s'utiliseronts sur les lits et les Map. 

#### Exemple : 

```
// Sur une liste
$couleurs: rouge, bleu, vert;

@each $couleur in $couleurs {
  .texte-#{$couleur} {
    color: $couleur;
  }
}
```

Sur ce bout de code, nous avons l'exemple pour une boucle sur une liste. 

On définit d'abord une liste de couleurs par exemple. Afin de pouvoir créer une boucle sur celle-ci. Dans ce bout de code, nous allons prendre l'exemple de each. 

Encore une fois elle se définit grâce à un  `@`. 

On va venir faire une boucle sur les paramètre de la list `$couleurs`. 



---

### Les fonctions

#### Exemple : 

```
@function rem($px) {
  @return $px / 16px * 1rem;
}
```

Sur ce bout de code, on vient en premier définir la fonction grâce à un `@`. 

C'est un morceau de code à qui nous avons donné un nom à qui on définit un paramètre, afin de pouvoir le réutiliser plusieurs fois. 

Quand on va alors l'appeller plus tard, celle-ci va donc retourner la donnée dont nous avons besoin sur le moment. Et dans le cas du bout de code utilisé elle nous retournera le résulat de `$px / 16px * 1rem;`.

--- 

### L'architecture

Pour ce qui est de l'architecture du SCSS celle-ci peut faire peur, car elle semble complexe au premier coup d'oeil.

#### Exemple : 

![Exemple d'une architecture](assets/Images/architecture.png)

Mais en réalité elle est assez simple à comprendre. Déjà vous pouvez voir comme nous en avons déjà parler le fichier avec les mixins, les variables. 

le dossier base, va avoir dedans les lignes de codes global par exemple la barre de nav, car celle-ci va revenir sur toutes les pages. Et pour celui du reset, c'est par exemple retirer le margin et le padding qui seront également déployable sur toute les pages du site. 

Les modules c'est pour des parties spécifiques du codes, et les pages et bien se sont les différentes pages du site internet. 

Maintenant pourquoi certains fichiers commence par `_` et d'autres non ? 

Car cela va dépendre de si nous voulons créer une page css ou notre code va être converti dedans ou non. 

S'il y a `_` cela ne créera pas de pas CSS et le code ne sera converti. Tandis que s'il n'y en a pas oui. 

Et du coup comment voir le code dans ceux qui ne le sont pas ? Grâce aux importation d'un fichier à un autre.

---

### L'installation

Maintenant que vous en savez plus sur les différences entre le CSS et le SCSS, nous allons pouvoir voir l'installation du SCSS. 

Pour cela il vous faudra d'abord télécharger le préprocesseur et une fois que cela sera fait, vous n'aurez plus qu'à écrire différentes commands dans le terminal de VSCode pour l'installer. 

En premier vous allez venir écrire : 


```
npm install -g sass
```
On va donc venir chercher précisément SASS vu que c'est cette "application" là qui nous interesse


Et une fois l'installation faite, nous allons pouvoir mettre la dernière command qui va nous permettre de lancer le SASS, et donc activer le lien entre le CSS et le SCSS, ce qui permettra la conversion du SCSS au CSS. 

```
 npm run build
```

---

**Documentation écrite par Elona Almeida.**