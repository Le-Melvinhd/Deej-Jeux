# 🎚️ Deej-Jeux

**Version 1.0.1** · par **LeMelvinHD**

Contrôle tes jeux et ton AutoHotkey directement depuis la barre des tâches de Windows, avec un système anti-ban intégré pour éviter les risques de bannissement.

---

## ✨ Fonctionnalités

- 🎮 **Ajouter un jeu autorisé !** : ajoute un jeu à la liste `config.yaml` (slider 4). AutoHotkey reste actif et les boutons du deej fonctionnent normalement.
- 🚫 **Ajouter un jeu Interdi Anti-Ban !** : ajoute un jeu à la liste anti-ban `jeu Interdi Anti-Ban.txt`.
- 🛡️ **Surveillance anti-ban** : un script PowerShell vérifie les jeux interdits et protège ton compte automatiquement.
- 🇫🇷 **Interface en français**.

---

## 🖥️ Menu de la barre des tâches

L'icône de deej se trouve dans la zone de notification, à côté de l'horloge. **Clic gauche** pour ouvrir le menu.

| Action | Description |
|---|---|
| **Ajouter un jeu autorisé !** | Choisit parmi les programmes avec une fenêtre visible. Ajouté sous `4:` dans `config.yaml`, sans doublon. |
| **Ajouter un jeu Interdi Anti-Ban !** | Même sélection. Ajouté dans `jeu Interdi Anti-Ban.txt`, une ligne par jeu, sans doublon. |
| **Quitter** | Ferme l'application. |

---

## 🛡️ Surveillance anti-ban

Le script PowerShell intégré fonctionne ainsi :

1. Toutes les **3 secondes**, il vérifie si un jeu de `jeu Interdi Anti-Ban.txt` est ouvert.
2. Si c'est le cas, **AutoHotkey se ferme automatiquement** pour éviter le risque de bannissement.
   > ⚠️ Pendant ce temps, les boutons du deej ne fonctionnent plus.
3. Une fois le jeu fermé (ou retiré de la liste), **AutoHotkey redémarre seul** et les boutons du deej refonctionnent.

Le fichier de liste est créé automatiquement s'il n'existe pas.

---

## 📁 Fichiers utilisés

| Fichier | Rôle |
|---|---|
| `config.yaml` | Configuration de deej, liste des jeux autorisés (slider 4) |
| `jeu Interdi Anti-Ban.txt` | Liste des jeux interdits, un `nom.exe` par ligne |

---

## 📋 Règles de développement

- Avancer étape par étape, sans modifier le code sans demande explicite.
- Afficher un message dans la console pour chaque action, et gérer toutes les erreurs.

---

## 🚧 À venir

- [ ] Brancher les deux actions au menu de la barre des tâches
- [ ] Lancer la surveillance anti-ban en arrière-plan avec deej
- [ ] Tests : ajout d'un jeu interdit, lancement, vérification de la fermeture et du redémarrage d'AutoHotkey

---
