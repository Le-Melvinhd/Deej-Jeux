
# Deej-Jeux
**Version 1.0.1** par LeMelvinHD
- **Ajouter un jeu Interdi Anti-Ban !** : choisit parmi les programmes ouverts avec une fenêtre visible. Le jeu est ajouté à la liste des jeux qui ferme AutoHotkey, puis synchronisé avec GitHub dans ton nouveaux antiban.txt.
- **Ajouter un jeu** : choisit parmi les programmes ouverts avec une fenêtre visible. Le jeu est ajouté à la liste des jeux, puis synchronisé avec GitHub et dans ton config.yaml.

![Capture d'écran](photo/Capture%20d'%C3%A9cran.png)

# Deej-Jeux
**Version 1.0.0** par LeMelvinHD
## Menu de la barre des tâches

# 🎚️ deej — Gestion des jeux avec GitHub

Ajoutez facilement vos jeux à la liste du **slider 4** et synchronisez cette liste avec un dépôt GitHub privé. deej peut synchroniser au démarrage, à intervalles réguliers ou à la demande depuis le menu de la barre des tâches.

---

## ✨ Fonctionnalités

- 🎮 **Ajouter un jeu** : choisit parmi les programmes ouverts avec une fenêtre visible. Le jeu est ajouté à la liste du slider 4, puis synchronisé avec GitHub.
- 🔄 **Synchroniser maintenant** : lance une synchronisation immédiate.
- 🧩 **Fusionner les listes** : les jeux locaux et ceux de GitHub sont fusionnés sans supprimer les entrées présentes d’un seul côté. Les doublons sont évités en comparant les noms de fichiers `.exe`, sans tenir compte de la casse ni des espaces superflus.
- 💾 **Mettre à jour la configuration** : après la synchronisation, la liste du slider 4 est enregistrée dans `config.yaml`, sans modifier les autres réglages.
- 🔔 **Notifications configurables** : les notifications liées à la synchronisation peuvent être activées ou désactivées.
- 🇫🇷 **Traduction française** : le programme et ses messages sont traduits en français.
- 🖼️ **Icônes personnalisées** : les icônes des éléments du menu sont intégrées à l’application lors de la compilation.

---

## 🖥️ Menu de la barre des tâches

L’icône de deej se trouve dans la zone de notification de Windows, près de l’horloge. Le menu permet d’accéder aux actions suivantes :

- **Ajouter un jeu** : affiche les programmes ouverts avec une fenêtre visible et ajoute le jeu sélectionné à la liste du slider 4.
- **Synchroniser maintenant** : synchronise immédiatement la liste avec GitHub et met à jour `slider_mapping.4` dans `config.yaml`.
- **Modifier la configuration** : ouvre le fichier de configuration.
- **Réanalyser les sessions audio** : actualise les sessions audio détectées.
- **Version** : affiche la version de deej. Cliquer sur cet élément ouvre la page GitHub du projet dans le navigateur par défaut.
- **Quitter** : ferme l’application.

---

## ☁️ Synchronisation avec GitHub

La synchronisation utilise le fichier `slider_mapping4.yaml` dans un dépôt GitHub privé. Elle peut être lancée automatiquement au démarrage, à intervalles réguliers, ou manuellement depuis le menu.

### Exemple de configuration

Ajoutez ces options à la section `sync` de votre `config.yaml` :

```yaml
sync:
  activer: true                    # Active ou désactive la synchronisation de la liste des jeux avec GitHub
  depot: Le-Melvinhd/deej-jeux     # Dépôt GitHub au format propriétaire/nom-du-dépôt
  fichier: slider_mapping4.yaml    # Fichier du dépôt contenant la liste des jeux du slider 4
  intervalle_minutes: 30           # Fréquence des synchronisations automatiques, en minutes
  synchro_au_demarrage: true       # Synchronise la liste au démarrage de deej
  notification_config: false       # false = notifications de synchronisation désactivées ; true = activées
