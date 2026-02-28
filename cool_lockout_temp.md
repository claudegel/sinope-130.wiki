****Attribut: cool_lockout_temp****

📘 **Description générale**

cool_lockout_temp est un paramètre avancé disponible sur les thermostats Sinopé TH65xxWF (modèles Heat/Cool).
Il définit la température extérieure minimale en dessous de laquelle le thermostat interdit le mode refroidissement pour protéger le système.

Ce paramètre est essentiel pour les systèmes :

* à thermopompe (heat pump),
* avec compresseur extérieur,

Lorsque la température extérieure descend sous la valeur configurée, le thermostat empêche l’activation du mode climatisation afin d’éviter d’endommager le compresseur.

⚠️ **Pourquoi cet attribut est considéré comme risqué**

Modifier cool_lockout_temp peut avoir des conséquences importantes :

* Risque d’endommagement du compresseur si le refroidissement est autorisé par temps froid.
* Usure prématurée du système si le compresseur démarre dans des conditions non sécuritaires.
* Inconfort thermique si la valeur est trop élevée et bloque inutilement le refroidissement.

Comportement imprévisible si la valeur ne correspond pas aux recommandations du fabricant du système HVAC.
Incompatibilité possible avec certains systèmes hybrides ou bi-énergie.

_Sinopé recommande généralement de ne modifier ce paramètre que si l’on connaît les spécifications du système HVAC._

🔢 **Valeurs possibles**

Valeurs typiques observées :

Min : 0 °C

Max : 15 °C

Incrément : 1 °C

Valeur par défaut : 12 °C

Ces valeurs peuvent varier selon :

le modèle exact (TH6500WF, TH6580WF, etc.),

la configuration du système HVAC,

🧠 **Comportement attendu**

Lorsque cool_lockout_temp est modifié :

Le thermostat compare la température extérieure à cette valeur.

* Si la température extérieure est inférieure, le mode refroidissement est désactivé.
* Si la température extérieure est supérieure, le refroidissement est autorisé.
* Le changement peut nécessiter un délai avant d’être appliqué.
* Certains systèmes peuvent afficher un message ou un état indiquant que le refroidissement est verrouillé.

Ce paramètre est souvent utilisé pour protéger les thermopompes dans les climats froids.

✔️ **Recommandations d’utilisation**

_Ne pas réduire la valeur en dessous des recommandations du fabricant HVAC._

* Conserver la valeur par défaut si vous n’êtes pas certain des spécifications du compresseur.
* Utiliser une valeur plus élevée si votre système est sensible au givre ou aux démarrages à froid.
* Vérifier si votre installation possède un capteur extérieur fiable.
* Éviter les modifications fréquentes : ce paramètre doit rester stable.

_En cas de doute, consulter un technicien HVAC._

🛠 **Notes spécifiques à Home Assistant (Neviweb130)**

L’intégration Neviweb130 classe cool_lockout_temp comme attribut risqué dans RISKY_ATTRIBUTES.

Lorsqu’un utilisateur modifie cet attribut :

Home Assistant génère une issue d’avertissement. L’issue inclut un lien vers cette page wiki.
L’objectif est d’informer l’utilisateur des risques potentiels. La modification n’est pas bloquée, 
mais elle est signalée comme potentiellement dangereuse.

📚 **Références Sinopé**

Documentation technique Sinopé – Thermostats Heat/Cool

Guides d’installation TH65xxWF

Guides d’utilisation

Documentation API (si disponible)