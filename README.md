# Velours 84

Synthétiseur virtuel pour Mac, dans l'esprit des polyphoniques analogiques du début des
années 80 : quatre caractères au choix, un sub propre et bien défini, et une section
« couleur » pour les hauts médiums.

Il fonctionne dans **Logic Pro** (Audio Unit, aussi pour GarageBand et MainStage), dans
les logiciels **VST3** (Ableton Live, Reaper, Cubase, Studio One…) et en **application
autonome**.

![Interface de Velours 84](interface.png)

## 1. Télécharger

**[Télécharger Velours84-macOS.zip](https://github.com/ghosteinsDTU/velours84-telechargement/releases/latest/download/Velours84-macOS.zip)**

Version 0.2 · 12 Mo · Mac Apple Silicon (M1 et suivants) ou Intel · macOS 11 (Big Sur)
ou plus récent.

Double-cliquez sur le zip téléchargé : un dossier `Velours 84` apparaît dans
Téléchargements.

## 2. Installer

Ouvrez l'application **Terminal** (Applications › Utilitaires), collez cette ligne et
appuyez sur Entrée :

```bash
bash ~/Downloads/"Velours 84"/installer.sh
```

Le script copie le plug-in au bon endroit et lève le blocage de macOS. Aucun mot de passe
n'est demandé.

Pourquoi le Terminal ? Velours 84 n'est pas « notarisé » par Apple : sans cette étape,
macOS refuse de le charger.

Si le dossier n'est pas dans Téléchargements : tapez `bash` suivi d'un espace, faites
glisser le fichier `installer.sh` dans la fenêtre du Terminal, puis appuyez sur Entrée.

## 3. L'ouvrir dans Logic Pro

1. **Quittez Logic** s'il était ouvert, puis relancez-le. Au démarrage, il analyse le
   nouveau plug-in (quelques secondes).
2. Créez une piste **Instrument logiciel**.
3. Dans la tranche de console, cliquez sur la case **Instrument** et choisissez
   **AU Instruments › Velours Audio › Velours 84 › Stéréo**.

## Si Velours 84 n'apparaît pas

- **Logic Pro › Réglages › Gestionnaire de modules** : tapez « Velours » dans la
  recherche, sélectionnez la ligne, puis cliquez sur
  **Réinitialiser et réanalyser la sélection**.
- Redémarrez le Mac, puis relancez Logic (macOS garde la liste des Audio Units en cache).
- Vérifiez l'installation dans le Terminal :

  ```bash
  auval -v aumu Vl84 Vlrs
  ```

  La dernière ligne doit indiquer `AU VALIDATION SUCCEEDED`.
- Message « impossible d'ouvrir… développeur non identifié » : relancez la commande
  d'installation de l'étape 2.

## Installer à la main, sans le script

1. Dans le Finder, menu **Aller › Aller au dossier…** (`Maj + Cmd + G`), collez

   ```
   ~/Library/Audio/Plug-Ins/Components
   ```

   et glissez-y **`Velours 84.component`**. Si le dossier `Components` n'existe pas,
   créez-le.
2. Dans le Terminal, collez :

   ```bash
   xattr -cr ~/Library/Audio/Plug-Ins/Components/"Velours 84.component"
   ```

   La commande ne répond rien quand tout s'est bien passé.
3. Quittez puis relancez Logic.

## Sans Logic

- **Autres logiciels** : le script installe aussi la version VST3. Relancez votre
  logiciel et faites-lui réanalyser ses plug-ins.
- **Sans séquenceur** : double-cliquez sur `Velours 84.app`, dans le dossier téléchargé,
  après avoir lancé le script. Elle se joue au clavier MIDI ou au clavier à l'écran.

## Vos sons

Un clic sur le nom du preset ouvre la bibliothèque ; l'icône disquette enregistre le son.
Chaque son enregistré est un fichier `.velours84` dans `Musique › Velours 84 › Presets`.
Pour partager un son, envoyez ce fichier ; pour en recevoir un, déposez-le sur la fenêtre
du synthé.

## Mettre à jour

1. Supprimez l'ancien dossier `Velours 84` de Téléchargements (sinon macOS nomme le
   nouveau « Velours 84 2 » et la commande relance l'ancienne version).
2. Téléchargez le nouveau zip et double-cliquez dessus.
3. Relancez la commande d'installation de l'étape 2, puis Logic.

Vos sons enregistrés ne sont pas touchés.

## Désinstaller

Supprimez `Velours 84.component` du dossier `~/Library/Audio/Plug-Ins/Components` et
`Velours 84.vst3` du dossier voisin `VST3`. Vos sons restent dans `Musique › Velours 84`.
