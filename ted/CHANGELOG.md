# Journal des versions

Nouveautés détaillées de chaque version : <https://ted-energy.fr/evolutions>

## 3.8.5.1

- **Correction d'un bug découvert sur le cloud Zendure** : un onduleur qui ne répondait plus recevait l'ordre d'arrêt en boucle, et pouvait rester muet. TedEnergy l'envoie désormais une fois, puis de plus en plus rarement, jusqu'au retour des mesures. La correction vaut pour toutes les marques et toutes les connexions.
- **Automatisations** : les valeurs des conditions sont alignées sur toutes les cartes ; les étiquettes passent sur la ligne du titre.
- **Optimisation générale de la solution.**

## 3.8.5

- **Modes plus clairs** : « Seul aux commandes » ou « En duo avec mon HEMS » ; chaque onduleur est « piloté par TedEnergy » ou « par son HEMS d'origine ».
- **Ajouter un onduleur, plus simple** : un seul bouton « Ajouter », en « Pas à pas » ou « Fiche complète » ; « Équipements » devient « Consommateurs ».
- **Interface plus courte** : phrases raccourcies, aide en trois niveaux, interrupteur « Réglages d'expert », Paramètres simplifiés.
- **Diagnostic** : rubriques de suivi toujours affichées, nouvelle page Températures, et page expérimentale Consommation prévue (interrupteur « Testeur »).
- **Automatisations en direct** : conditions et résultat affichés en temps réel ; garde-fou solaire de la charge « Auto / Actif / Inactif ».
- **Contrats d'électricité** : nouvelles offres (Zen Estival, OctoSaisons, Charge'Heures, week-end) et prix de revente variable.
- **Bilans** par semaine et par mois, **santé des batteries** plus juste, **sauvegarde** restaurable élément par élément.
- **Connecteurs** : EcoFlow STREAM, Hoymiles HiBattery 1920 AC et APsystems EZHI (expérimentaux) ; Shelly choisis dans une liste.
- **Store, fonctions refaites** : « Vendre mon électricité », « Protection des onduleurs », « Gestion des jours rouges », « Charge selon la météo », « Débridage de la décharge ».
- **Store, autres changements** : « Calibration programmée » avec une date par onduleur ; « Bridage de l'injection réseau » ; « Surplus vers le ballon d'eau chaude » retiré ; onduleur simulé et démo complète hors de la limite de licence.
- **Store et licence** : nombre d'installations par fonction ; conditions d'utilisation à accepter.
- **Traductions** anglais, espagnol et allemand complétées ; optimisation générale de la solution.

## 3.8.4

- **Nouveaux widgets** : « Compteur en direct » et « Batterie en euros ».
- **Une fenêtre détaillée** par équipement et par onduleur, et **comparaison des onduleurs** (Diagnostic).
- **Priorité de charge** des onduleurs.
- **5 nouveaux connecteurs expérimentaux** : Jackery, Anker SOLIX X1, Growatt, Sofar, sonnen.
- **Store** : badge « Populaire » sur les fonctions les plus utilisées.
- **Contribuer** : onglet « Bugs connus » et conversation privée avec l'équipe pour chaque bug ou demande d'évolution (avec pièces jointes et notification, y compris sur l'application Android).
- **Licence** : revalidation par Internet requise régulièrement (7 jours pour FREE et START, 31 jours pour Premium).
- **Pays et langue** de TedEnergy transmis à ted-energy.fr pour des statistiques (jamais de position ni de ville), et profil facultatif dans « Mon compte ».
- **Intervalle minimal entre deux consignes** respecté strictement (Anker, EcoFlow…).
- **Thème** : « Automatique (soleil) » clair le jour et sombre la nuit, ou « Automatique (système) ».
- **Optimisation générale de la solution.**

## 3.8.3

- **Assistant « Ajouter un onduleur »** pas à pas, toutes marques, avec détection automatique des batteries.
- **Nouveaux connecteurs expérimentaux**, sans Home Assistant ni Internet : Anker SOLIX, APsystems EZ1, SolarEdge, Kostal, Alpha ESS, SolaX, Fox ESS, SMA, SunSpec, Huawei et Hoymiles.
- **Comparer** : simulateur d'achat, contrat d'électricité et classements de la communauté.
- **État de santé de chaque batterie.**
- **Prévision solaire sur 7 jours.**
- **Plusieurs compteurs d'électricité** additionnés, et contrat « Prix au marché ».
- **Store** : « Charge planifiée renforcée », « Renfort de l'abonnement », température des onduleurs, onduleur simulé et mode démo complète.
- **Sauvegarde complète** en un fichier.
- **Maison 3D** : forêt, onduleurs visibles, voiture détaillée.
- **Licence FREE** : 3 onduleurs pilotés, 1 automatisation, 1 fonction du Store, réseau monophasé ; une licence arrivée à son terme passe automatiquement en FREE.
- **« Mon espace client »** dans la barre du haut.
- **Optimisation générale de la solution.**

## 3.8.2

- **Interface en quatre langues** : français, English, Español, Deutsch.
- **Page « Contribuer »** : proposer et voter des évolutions, signaler un bug, gagner des mois de licence offerts.
- **Documentation en ligne** publique sur ted-energy.fr/documentation.
- **Nouveaux connecteurs directs expérimentaux**, dont Solakon ONE et GoodWe.
- **Maison 3D** : ciel, météo de l'heure et arbres redessinés.
- **Diagnostic › Rendement** de chaque onduleur.
- **Optimisation générale de la solution.**

## 3.8.1

- **Tableau de bord à widgets**, en placement aligné ou libre (Économies, Prochaine période tarifaire, Énergie des batteries…).
- **Store de fonctionnalités** prêtes à activer (Réserve de secours, Vente du surplus au bon moment, Veille de jour rouge, Mode vacances, Alertes d'anomalie…).
- **Menu « Appareils »** : onduleurs et équipements réunis.
- **Prévision solaire apprise sur votre installation**, avec mesure par satellite et historique des prévisions.
- **Énergie réelle des batteries** : niveau pondéré et énergie stockée.
- **Partage d'automatisations** et bibliothèque de la communauté.
- **Plusieurs compteurs électriques** classés par priorité.
- **Protection du tableau électrique** contre la surcharge.
- **Diagnostic › Sonde Modbus.**
- **Optimisation générale de la solution.**

## 3.7.11

- **Flux d'énergie sur 24 heures** pour le diagramme « Où passe l'énergie ».

## 3.7.10

- **Appareils et connexions** : un appareil se déclare une fois avec toutes ses connexions, chacune testable à part.
- **Prévision de la production solaire** à 24 h et 48 h.
- **Automatisations** : reprise après redémarrage, nouvelles variables, dernière activité affichée.
- **Phase des onduleurs** détectée automatiquement en triphasé.
- **Indevolt et IsyPower** : deux marques distinctes.
- **Niveaux de batterie** réglables à glisser.
- **Paramètres réorganisés**, Diagnostic par type de connexion, Sauvegarde et versions réunies.
- **Bouton « Soutenir le projet »** dans la barre du haut.
- **Optimisation générale de la solution.**

## 3.7.9

- **Retour à une version précédente** depuis l'interface, en gardant vos réglages.
- **Priorité de décharge « basse »** mieux respectée.
- **Test d'ensemble des fiches d'onduleurs**, toutes marques.
- **Optimisation générale de la solution.**

## 3.7.8

- **Charge sur surplus** : seuil d'export réglable de 30 à 400 W.
- **Consigne modifiée par un autre système** (application du fabricant, autre HEMS) détectée.
- **Optimisation générale de la solution.**

## 3.7.7

- **Test de validation des onduleurs** (Diagnostic › Test des onduleurs), toutes marques.
- **Connecteur Indevolt / IsyPower.**
- **Sécurité renforcée** : un onduleur supprimé ou modifié est d'abord mis à l'arrêt.
- **Optimisation générale de la solution.**

## 3.7.6

- **Alerte « Consignes sans effet »** (tableau de bord, notification, téléphone).
- **Optimisation générale de la solution.**

## 3.7.5

- **Borne de recharge pilotée**, sans décharger les batteries de la maison pour la voiture.
- **V2G (expérimental)** : la voiture sert de batterie à la maison.
- **Priorité de décharge** des onduleurs : basse, moyenne ou élevée.
- **Zendure en MQTT local** : modèles récents pris en charge.
- **Optimisation générale de la solution.**

## 3.7.4

- **Le logiciel s'appelle TedEnergy.**
- **Connecteurs d'appareils** : Zendure en API locale, cloud EcoFlow et Indevolt (expérimentaux) ; le cloud Zendure n'est plus expérimental.
- **Serveur MQTT intégré** et appareils au format MQTT de Home Assistant (OpenDTU, Shelly, Tasmota, ESPHome…).
- **Automatisations** : dossiers, notification sur le téléphone, gestion des automatisations concurrentes.
- **Prix de l'abonnement** par mois ou par jour.
- **Optimisation générale de la solution.**

## 3.7.3

- **Maison 3D** dans le flux d'énergie en direct.
- **Équipements** : ballon d'eau chaude, pompe à chaleur, piscine, chauffage… avec bilan par équipement.
- **Borne de recharge** : niveau de la voiture, borne bidirectionnelle, affichage dans l'application Android.
- **Optimisation générale de la solution.**

## 3.7.2

- **Cloud Zendure** et **serveur MQTT intégré** (expérimentaux).
- **Nouvelle page Diagnostic.**
- **Journal des onduleurs** avec sa visionneuse.
- **Batteries des onduleurs** détectées automatiquement.
- **Régulation plus rapide.**
- **Optimisation générale de la solution.**

## 3.7.1

- **Onduleurs hybrides de toutes marques** : fiche adaptée à la marque et au modèle.
- **Page Équipements** : borne de recharge, prises, autres appareils.
- **Charge optimisée** (expérimental).
- **« Régler avec une IA »** : texte prêt à copier pour ChatGPT, Claude, Le Chat ou Gemini.
- **Page Paramètres refaite**, avec recherche.
- **Puissance souscrite** : plafonne les puissances prises au réseau.
- **Optimisation générale de la solution.**

## 3.7

- **Automatisations réunies** dans une seule page.
- **Espace client ted-energy.fr** : licences, machines, demandes de prolongation.
- **Assistance à distance** par le support (case à cocher, désactivée par défaut).
- **Console d'entreprise** pour les entreprises multi-sites.
- **Rapports PDF** et **bilan énergétique** améliorés, avec l'énergie injectée par période tarifaire.
- **Optimisation générale de la solution.**

## 3.6

- **Réseau triphasé** : lecture des trois phases et régulation par phase.
- **Automatisations de fonctionnement** de la régulation.
- **Onduleurs solaires sans batterie** (micro-onduleurs Hoymiles via OpenDTU, autres marques).
- **Objectif au compteur** unique, avec variation possible selon la période de l'année.
- **Tableau de bord allégé.**

## 3.5

- **Licences** FREE, ACCESS et FULL POWER, avec demande de prolongation.
- **Nouvelle version signalée** dans l'interface et dans l'application mobile.

## 3.4

- **Installation depuis le dépôt TED** : mises à jour signalées par Home Assistant.
- **Licence gratuite** obtenue directement depuis TED.
- **Abonnement et tarifs** : jusqu'à 6 prix (Tempo, heures super creuses…).
- **Rapports PDF** quotidiens, hebdomadaires ou mensuels.
- **Assistant de démarrage** à la première utilisation.

## Première version en application Home Assistant

- TED s'installe directement dans Home Assistant OS, sans Docker.
- Interface dans la barre latérale de Home Assistant.
- Connexion à Home Assistant automatique, sans jeton d'accès.
- Données dans le dossier `local_ted` du partage `app_configs`, incluses dans
  les sauvegardes de Home Assistant (hors journaux, purgés automatiquement).
