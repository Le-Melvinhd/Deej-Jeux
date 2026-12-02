# Deej-Jeux
**Version 1.0.0**
## Menu de la barre des tâches

Le menu de deej permet d’accéder rapidement aux principales actions de l’application :

- **Ajouter un jeu** : affiche les programmes ouverts avec une fenêtre visible. Le programme sélectionné est ajouté à la liste de jeux associée au slider 4, puis synchronisé avec GitHub.
- **Synchroniser maintenant** : lance immédiatement la synchronisation avec GitHub. Les listes locale et distante sont fusionnées sans supprimer les jeux déjà présents d’un côté ou de l’autre. La liste fusionnée est enregistrée sur GitHub et dans `slider_mapping.4` de `config.yaml`.
- **Modifier la configuration** : ouvre le fichier de configuration.
- **Réanalyser les sessions audio** : actualise les sessions audio détectées.
- **Version** : affiche la version de deej. Cliquer sur cet élément ouvre la page GitHub du projet dans le navigateur par défaut.
- **Quitter** : arrête l’application.
- **Traduction française** : l’interface et les messages du programme sont traduits en français.

Les icônes personnalisées des éléments du menu sont intégrées à l’application lors de la compilation.

### Synchronisation de la liste des jeux

La synchronisation peut être activée ou désactivée dans `config.yaml`. Voici les options disponibles :

```yaml
sync:
  activer: true                    # Active ou désactive la synchronisation de la liste des jeux avec GitHub
  depot: Le-Melvinhd/deej-jeux     # Dépôt GitHub au format propriétaire/nom-du-dépôt
  fichier: slider_mapping4.yaml    # Fichier du dépôt contenant la liste des jeux autorisés pour le slider 4
  intervalle_minutes: 30           # Fréquence des synchronisations automatiques, en minutes
  synchro_au_demarrage: true       # Synchronise la liste au lancement de deej
  notification_config: false       # false = notifications de synchronisation désactivées ; true = activées
  token: "TON_JETON_GITHUB"        # Jeton autorisé à accéder au dépôt privé
