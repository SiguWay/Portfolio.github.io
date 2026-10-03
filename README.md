# Portfolio Personnel "Arcade" & Projets Informatiques

*(Initialement développé dans le cadre d'un projet universitaire, ce site a évolué pour devenir mon portfolio officiel regroupant l'ensemble de mes réalisations).*

## Informations
* **Auteur :** Simon LAMBERT
* **Technologies :** HTML5, CSS3, Python, C++

## 1. Thème du portfolio
Pour ce site, j'ai choisi de réaliser une interface avec une esthétique **Rétro / Arcade**.
L'objectif est de créer une expérience immersive rappelant les menus de jeux vidéo, tout en présentant de manière professionnelle mes compétences et mes différents projets techniques (développement logiciel, électronique embarquée, web).

Le design repose sur :
* Un effet "Glassmorphism" (fond effet verre flouté).
* Une navigation type "Bento" sur l'accueil.
* Des animations fluides et des interactions sonores/visuelles.

## 2. Structure des fichiers
Voici l'organisation actuelle du dépôt :

```text
/
├── index.html          # Page d'accueil (Menu principal & grille Bento des projets)
├── projet.html         # Présentation détaillée des projets (Arcade, Scraper FC24, ESP32, QR Code)
├── contact.html        # Page de formulaire de contact (visuel)
├── README.md           # Ce fichier explicatif
├── css/
│   └── style.css       # Feuille de style unique (variables, responsive, animations)
├── img/
│   ├── background.svg  # Fond d'écran principal (vectoriel)
│   ├── arcade.svg      # Visuel de la borne d'arcade 3D
│   ├── montage.jpg     # Photo globale du circuit ESP32
│   └── montage_vue_lcd.jpg # Focus sur l'écran LCD du projet météo
├── audio/
│   └── audio.mp3       # Ambiance sonore du site
└── video/
    └── project_demo.mp4 # Vidéo de démonstration de la borne d'arcade
```

## 3. Difficultés rencontrées et Solutions (Développement Frontend)

Durant la conception de l'interface graphique, j'ai fait face à plusieurs défis techniques :

  * L'affichage format "Bento" (Grille irrégulière) :
    Difficulté : Créer une mise en page dynamique où les éléments ont des tailles différentes (certains carrés, d'autres rectangulaires) tout en restant parfaitement alignés.
    Solution : J'ai utilisé CSS Grid. J'ai défini une grille de base avec 4 colonnes (grid-template-columns: repeat(4, 1fr)). Pour les éléments plus grands, j'ai créé des classes spécifiques (.large, .wide) qui utilisent la propriété span (ex: grid-column: span 2) pour fusionner plusieurs cellules.

  * Conflit de règles CSS (La Cascade) :
    Difficulté : Sur la version mobile, ma vidéo refusait de s'agrandir et restait bloquée à 30% de largeur, malgré ma règle width: 100% dans la Media Query.
    Solution : J'ai compris que l'ordre du code est crucial. Ma règle générale (30%) était écrite après ma Media Query dans le fichier CSS, elle écrasait donc la règle mobile. J'ai résolu le problème en déplaçant les styles généraux avant les @media, respectant ainsi l'ordre de lecture du navigateur.
