# TedEnergy

TedEnergy est un HEMS multi-marques pour Home Assistant : il pilote
ensemble vos onduleurs et batteries solaires, quelle que soit leur marque, à
partir des mesures de votre compteur d'électricité. Il charge les batteries avec
le surplus solaire et les décharge quand la maison consomme, pour acheter le
moins possible au réseau.

Guide complet, avec captures et dépannage :
<https://ted-energy.fr/installation/home-assistant>

## Avant de commencer

- Vos onduleurs et batteries sont visibles dans Home Assistant (intégration de
  leur marque).
- Votre compteur d'électricité remonte dans Home Assistant (mesure positive en
  import, négative en injection), ou un compteur Shelly est lisible sur le réseau.
  En triphasé : une entité par phase, ou un Shelly Pro 3EM (les trois phases
  lues en une seule requête).
- C'est tout : la licence TED, gratuite, s'obtient depuis TED au premier
  lancement (prénom et email).

## Première mise en route

1. Onglet **Info** : activez **Démarrage au boot**, **Chien de garde** et
   **Afficher dans la barre latérale**, puis cliquez sur **Démarrer**.
2. Ouvrez TED : entrée **TED** de la barre latérale, ou bouton
   **Ouvrir l'interface web**.
3. L'assistant de démarrage vous propose la licence gratuite : indiquez votre
   prénom et votre email, TED l'obtient auprès de ted-energy.fr et l'active
   tout seul. Vous avez déjà un fichier de licence ? Page **Paramètres** →
   **Sauvegarde, restauration et licence** → **Importer une licence…**.
4. Suivez la mise en route (compteur, puis onduleurs) :
   <https://ted-energy.fr/mise-en-route>

## Connexion à Home Assistant

Automatique : TED utilise l'accès fourni par Home Assistant. Il n'y a ni adresse
ni jeton d'accès à saisir (ces réglages sont masqués dans les Paramètres de TED).

## Options

- **Journal détaillé** : affiche chaque cycle de régulation dans l'onglet
  **Journal**. Utile pour un diagnostic, à désactiver ensuite.
- **Conservation des journaux (jours)** : TED écrit 20 à 30 Mo de journaux par
  jour ; au-delà de ce nombre de jours, les plus anciens sont supprimés.

## Réseau et application mobile

La rubrique **Réseau** de l'onglet **Configuration** publie l'interface de TED
sur un port de la machine Home Assistant (**5001** par défaut) :
`http://<adresse de Home Assistant>:5001`. C'est l'adresse à utiliser pour
l'application Android TED et pour l'accès à distance (voir dans TED :
Paramètres → Application mobile et accès à distance).

Si vous videz ce champ, TED reste accessible depuis la barre latérale de Home
Assistant, mais plus depuis le téléphone.

Cette adresse directe affiche l'interface **en plein écran, sans la barre
latérale ni l'en-tête de Home Assistant**. Utilisez l'adresse IP de la machine
plutôt que `homeassistant.local` (ce nom peut se résoudre en IPv6, que le port
ne sert pas). Depuis la barre latérale, TED propose ce lien dans un bandeau.

Le second port, **5004/tcp** (vide par défaut), ne sert qu'à la **console
d'entreprise** : plusieurs installations reliées par le réseau privé d'une
entreprise (VPN), administrées depuis une console, sans Internet. Donnez-lui un
port seulement si vous l'utilisez (dans TED : Paramètres → Console
d'entreprise), et ne l'ouvrez jamais vers Internet.

Le port **1885/tcp** (vide par défaut) sert au **serveur MQTT intégré** de TED
(expérimental) : les onduleurs Zendure qui proposent « Contrôle MQTT » dans
l'application Zendure, et les appareils qui publient au format MQTT de Home
Assistant (OpenDTU, Shelly, Tasmota…), s'y connectent directement, sur votre
réseau local, sans serveur Mosquitto à installer. Saisissez 1885 dans ce champ
seulement si vous l'utilisez (dans TED : Paramètres → Serveur MQTT, qui
affiche l'adresse, le port, l'utilisateur et le mot de passe à saisir dans
l'application Zendure). TED peut aussi l'ouvrir lui-même (bouton « Ouvrir le
port et redémarrer TED », étape 2 de la mise en service). Ne l'ouvrez jamais
vers Internet.

Le port **8883/tcp** (vide par défaut) est le même serveur MQTT, en liaison
chiffrée : il ne sert qu'aux **Hyper 2000** passés en MQTT local (essai). Saisissez
8883 dans ce champ, puis allumez « Port chiffré 8883 pour les Hyper 2000 » dans
TED (Paramètres → Serveur MQTT → Serveur intégré). L'appareil n'accepte que ce
numéro de port : il doit être libre (l'application Mosquitto peut l'utiliser).

Le port **8887/tcp** (vide par défaut) reçoit une **borne de recharge** reliée
directement à TED par le protocole OCPP 1.6 J (expérimental). TED l'ouvre
lui-même (Consommateurs → fiche de la borne → « Directement (OCPP) » → « Ouvrir
le port et redémarrer TED ») ; vous pouvez aussi saisir 8887 dans ce champ. Ne
l'ouvrez jamais vers Internet.

## Connecteurs d'appareils

Paramètres → Système → Connecteurs d'appareils relie TED directement à vos
onduleurs, sans passer par une intégration de Home Assistant :

- sur votre réseau, par l'API locale ou le Modbus TCP de l'appareil : Zendure
  (SolarFlow récents), Indevolt, IsyPower, Marstek, Anker SOLIX, Victron,
  Sungrow, Sigenergy, Solakon, GoodWe, Sessy, Huawei, SMA, Fox ESS, SolaX,
  Alpha ESS, Kostal, SolarEdge, Growatt, Sofar, E3/DC, Solis, Dyness, SunEnergyXT,
  la plateforme AECC (Sunpura, Lunergy, AEG, TSUN…), sonnen, APsystems, les appareils
  SunSpec (dont Fronius) et les micro-onduleurs Hoymiles par OpenDTU ;
- par le serveur MQTT intégré de TED : Hoymiles MS-A2 et Jackery SolarVault ;
- par le cloud du fabricant : Zendure et EcoFlow.

Seuls Zendure, Indevolt et IsyPower sont testés et validés ; les autres sont
expérimentaux. Préférez la connexion locale quand l'appareil la propose : plus
rapide et sans Internet.
Un appareil en API locale s'ajoute par son adresse IP (la recherche automatique
sur le réseau peut ne pas aboutir depuis une application) ; réservez cette
adresse dans votre box.

## Valeurs de TED dans Home Assistant

TED peut publier ses valeurs (appareils des connecteurs d'appareils, régulation) dans
Home Assistant, en lecture seule : Paramètres → Valeurs pour Home Assistant.
Avec l'application **Mosquitto broker** installée, l'adresse et les
identifiants du serveur MQTT sont fournis automatiquement par Home Assistant
(rien à saisir) et les entités apparaissent d'elles-mêmes dans Paramètres →
Appareils et services → MQTT. Mode d'emploi complet : Paramètres › Valeurs pour Home Assistant, dans TedEnergy.

## Vos données

Réglages, onduleurs, historique, licence et journaux sont enregistrés dans le
dossier `local_ted` (installation manuelle) ou `<identifiant>_ted` (installation
depuis le dépôt TED) du partage Samba `app_configs` (anciennement
`addon_configs`). Ils sont conservés lors des mises à jour et inclus dans les
sauvegardes de Home Assistant, à l'exception des journaux.

### Venir d'une installation Docker de TED

1. Dans l'ancienne installation, arrêtez TED.
2. Ici, arrêtez l'application TED.
3. Copiez le contenu de l'ancien dossier `runtime` dans le dossier
   `local_ted/runtime` du partage `app_configs`.
4. Démarrez l'application TED : vous retrouvez vos réglages et votre licence.

N'utilisez pas les deux installations en même temps : elles piloteraient les
mêmes onduleurs.

## Mise à jour

**Installé depuis le dépôt TED** (Boutique → ⋮ → Dépôts) : Home Assistant
signale lui-même chaque nouvelle version de TED ; cliquez sur **Mettre à jour**
(ou activez **Mise à jour automatique** dans l'onglet Info).

**Installé à la main** (applications locales) :

1. Téléchargez le nouveau paquet sur <https://ted-energy.fr/telecharger>
   (choix « Home Assistant »).
2. Remplacez le dossier `ted` des applications locales (partage `local_apps`,
   anciennement `addons`) par celui du paquet : même méthode qu'à
   l'installation, la commande du Terminal le fait d'elle-même.
3. Paramètres → Applications → Boutique → menu ⋮ → **Rechercher des mises à
   jour**, puis **Mettre à jour** sur TED.

### Revenir à une version précédente (à partir de la 3.7.10)

Si une nouveauté pose problème, ouvrez TedEnergy puis **Paramètres › Système ›
Version** : la version en service et les deux versions précédentes contenues
dans l'application y sont listées (aucun téléchargement). Choisissez **Revenir à
cette version** : TedEnergy montre ce que vous perdez, prend un point de
restauration de votre configuration puis redémarre. Vos réglages, votre licence
et votre historique sont conservés. **Annuler le changement** remet la
configuration d'avant. Une mise à jour de l'application par Home Assistant
rétablit la version la plus récente.

Vous pouvez aussi, dans Home Assistant, restaurer la sauvegarde faite avant la
mise à jour (Paramètres › Système › Sauvegardes › restaurer **seulement**
l'application TedEnergy).

### Passer de l'installation manuelle au dépôt TED

Les deux installations n'ont pas le même dossier de données (`local_ted` pour
l'installation manuelle, `<identifiant>_ted` pour le dépôt) :

1. Ajoutez le dépôt TED et installez TED depuis la Boutique, sans le démarrer.
2. Arrêtez l'ancienne application TED (applications locales).
3. Copiez `local_ted/runtime` dans le dossier `…_ted/runtime` du partage
   `app_configs`.
4. Démarrez la nouvelle application, vérifiez vos réglages, puis désinstallez
   l'ancienne.

## Dépannage

- **Onglet Journal** : messages de démarrage de TED et erreurs.
- **L'installation échoue** : la machine doit avoir accès à Internet pendant
  l'installation (téléchargement de l'image de TED depuis Docker Hub).
- **Le compteur ou les onduleurs ne remontent pas** : dans TED, Paramètres →
  Connexion Home Assistant et compteur → **Tester**, puis vérifiez les noms
  d'entités (ils doivent exister dans Outils de développement → États).
- **Le port 5001 est déjà utilisé** : choisissez un autre port dans
  Configuration → Réseau (entre 5000 et 5009 pour que l'application mobile le
  trouve toute seule), puis redémarrez TED.

Aide et communauté : <https://discord.gg/BNy9QkPMkZ>
