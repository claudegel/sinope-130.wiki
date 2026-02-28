**Neviweb130 – Documentation des attributs risqués**

Bienvenue dans la documentation officielle des attributs risqués de l’intégration Neviweb130 pour Home Assistant.

Cette section du wiki a pour objectif d’expliquer en détail les paramètres avancés des appareils Sinopé qui peuvent entraîner un comportement imprévisible, une surconsommation ou une usure prématurée lorsqu’ils sont modifiés sans connaissance approfondie.

L’intégration Neviweb130 détecte automatiquement les modifications de ces attributs et affiche une alerte dans Home Assistant, accompagnée d’un lien vers la page correspondante de ce wiki.

📘 **Qu’est‑ce qu’un attribut risqué ?**

Un attribut risqué est un paramètre interne d’un appareil Sinopé qui :

* influence directement la régulation thermique ou électrique,
* peut modifier le comportement de l’appareil de manière importante,
* peut entraîner des effets secondaires non évidents,
* n’est généralement pas destiné à être modifié par l’utilisateur moyen,
* nécessite une compréhension technique ou une validation via la documentation Sinopé.

Ces attributs sont listés dans RISKY_ATTRIBUTES dans le code de l’intégration.

📚 **Documentation par attribut**

Chaque attribut risqué possède une page dédiée expliquant :

* son rôle,
* les valeurs possibles,
* les risques associés,
* les recommandations d’utilisation,
* les références Sinopé.

Attributs documentés

(Les pages pour les attributs risqués apparaîtront ici au fur et à mesure que je les crées.)

🛠 **Comment Home Assistant utilise cette documentation**

Lorsqu’un utilisateur modifie un attribut risqué via Home Assistant :

* L’intégration Neviweb130 détecte la modification.
* Une issue d’avertissement est générée automatiquement.
* L’issue contient un lien direct vers la page wiki de l’attribut.
* L’utilisateur peut consulter cette documentation pour comprendre les implications.

Ce mécanisme permet d’informer sans bloquer l’utilisateur, tout en évitant des erreurs potentiellement coûteuses.

🤝 **Contributions**

je vais enrichir cette documentation progressivement, au fur et à mesure que les informations dans la documentation Sinopé ou via des tests réels seront validés.

Les contributions de la communauté sont également les bienvenues.
