****Attribut: cycle_length****

📘 **Description générale**

cycle_length détermine la durée du cycle de chauffage utilisé par le thermostat pour activer et désactiver la charge.
Il s’agit d’un paramètre avancé qui influence directement la manière dont l’appareil module la puissance pour maintenir la température cible.

Cet attribut est présent sur plusieurs thermostats Sinopé, notamment :

TH1124WF / TH1123WF

TH1500ZB / TH1400ZB

Certains modèles fil pilote ou plancher chauffant

Selon la documentation Sinopé, ce paramètre est destiné aux installateurs ou aux utilisateurs avancés, car il modifie le comportement interne du thermostat.

⚠️ **Pourquoi cet attribut est considéré comme risqué**

Modifier cycle_length peut entraîner :

* des cycles trop courts, provoquant une usure prématurée du relais
* des cycles trop longs, entraînant un inconfort thermique
* une surconsommation d’énergie
* un comportement imprévisible selon le type de charge (plinthe, convecteur, plancher)
* des écarts de température plus importants que prévu
* des interactions indésirables avec la régulation PID interne

****Sinopé recommande généralement de ne modifier ce paramètre que si l’on comprend parfaitement son impact.****

🔢 **Valeurs possibles**

(À valider avec la documentation Sinopé pour chaque modèle)

Valeurs typiques observées :

Min : 15 secondes

Max : 15 minutes

Valeur par défaut : 15 secondes

****Certaines variantes Zigbee ou Wi‑Fi peuvent avoir des plages différentes.****

🧠 **Comportement attendu**

Lorsque cycle_length est modifié :

* le thermostat ajuste la durée de ses cycles ON/OFF
* la régulation devient plus ou moins agressive selon la valeur choisie
* un cycle court → réaction rapide mais usure accrue
* un cycle long → réaction lente mais plus douce
* certains appareils peuvent nécessiter un redémarrage ou un délai avant que la modification soit appliquée
* la stabilité thermique peut varier selon le type de chauffage

__Les appareils Sinopé utilisent une régulation proportionnelle (ou PID selon les modèles), et cycle_length influence directement cette logique.__

✔️ Recommandations d’utilisation

__Ne modifier cycle_length que si nécessaire.__

* Conserver la valeur par défaut pour la majorité des installations.
* Utiliser des cycles plus longs pour les planchers chauffants (inertie élevée).
* Utiliser des cycles plus courts uniquement pour des charges très réactives (rare).
* Éviter les valeurs extrêmes sauf cas très particulier.
* Toujours observer le comportement du chauffage après modification.

🛠 **Notes spécifiques à Home Assistant (Neviweb130)**

L’intégration Neviweb130 classe cycle_length comme attribut risqué dans RISKY_ATTRIBUTES.

Lorsqu’un utilisateur tente de modifier cet attribut :

Home Assistant affiche une issue d’avertissement. L’issue explique le risque potentiel.
Un lien vers cette page wiki est fourni l’utilisateur peut ainsi comprendre l’impact de sa modification.
L’objectif est d’éviter des comportements imprévisibles ou dangereux

Cette protection n’empêche pas la modification, mais informe l’utilisateur.

📚 Références Sinopé

(À compléter lorsque tu auras validé les sources officielles)

Documentation technique Sinopé – Thermostats

Guides d’installation

Guides d’utilisation

Documentation API (si disponible)