****Attribut: heat_lockout_temp****

📘 **Description générale**

heat_lockout_temp est un paramètre avancé disponible sur les thermostats Sinopé TH65xxWF (modèles Heat/Cool).
Il définit la température extérieure maximale au-dessus de laquelle le thermostat interdit le mode chauffage pour protéger le système ou optimiser l’efficacité énergétique.

Ce paramètre est particulièrement important pour :

* les systèmes à thermopompe (heat pump),
* les systèmes hybrides (thermopompe + chauffage auxiliaire),
* les installations bi-énergie,
* les systèmes où le chauffage ne doit pas fonctionner au‑delà d’une certaine température extérieure.

Lorsque la température extérieure dépasse la valeur configurée, le thermostat empêche l’activation du mode chauffage.

⚠️ **Pourquoi cet attribut est considéré comme risqué**

Modifier heat_lockout_temp peut entraîner :

* Blocage involontaire du chauffage, causant un inconfort important.
* Surchauffe ou inefficacité si la valeur est trop élevée et empêche la thermopompe de fonctionner dans sa plage optimale.
* Augmentation des coûts énergétiques si le chauffage auxiliaire est sollicité inutilement.
* Comportement imprévisible si la valeur ne correspond pas aux recommandations du fabricant HVAC.
* Conflits avec la logique interne du système (thermopompe, chauffage d’appoint, bi-énergie).

_Ce paramètre doit être ajusté uniquement par des utilisateurs avancés ou des techniciens HVAC._

🔢 Valeurs possibles

Valeurs typiques observées :

Min : −30 °C

Max : 15 °C

Incrément : 1 °C

Valeur par défaut : 5 °C

Ces valeurs peuvent varier selon :

* le modèle exact (TH6500WF, TH6580WF, etc.),
* la configuration du système HVAC,
* la présence d’un capteur extérieur.

🧠 **Comportement attendu**

Lorsque heat_lockout_temp est modifié :

* Le thermostat compare la température extérieure à cette valeur.
* Si la température extérieure est supérieure, le mode chauffage est désactivé.
* Si la température extérieure est inférieure, le chauffage est autorisé.

Le changement peut nécessiter un délai avant d’être appliqué.
Certains systèmes peuvent afficher un état indiquant que le chauffage est verrouillé.

Ce paramètre est souvent utilisé pour :

* empêcher la thermopompe de fonctionner à des températures inefficaces,
* forcer le chauffage auxiliaire en dessous d’un seuil,
* optimiser les coûts dans les systèmes bi-énergie.

✔️ **Recommandations d’utilisation**

_Ne pas augmenter la valeur au‑delà des recommandations du fabricant HVAC._

* Conserver la valeur par défaut si vous n’êtes pas certain des spécifications du système.
* Utiliser une valeur plus basse pour maximiser l’efficacité de la thermopompe.
* Utiliser une valeur plus élevée dans les systèmes bi-énergie (ex. gaz + électricité).
* Éviter les modifications fréquentes : ce paramètre doit rester stable.
* En cas de doute, consulter un technicien HVAC.

🛠 **Notes spécifiques à Home Assistant (Neviweb130)**

L’intégration Neviweb130 classe heat_lockout_temp comme attribut risqué dans RISKY_ATTRIBUTES.

Lorsqu’un utilisateur modifie cet attribut :

* Home Assistant génère une issue d’avertissement.
* L’issue inclut un lien vers cette page wiki.
* L’objectif est d’informer l’utilisateur des risques potentiels.
* La modification n’est pas bloquée, mais elle est signalée comme potentiellement dangereuse.

📚 **Références Sinopé**

Documentation technique Sinopé – Thermostats Heat/Cool

Guides d’installation TH65xxWF

Guides d’utilisation

Documentation API (si disponible)