# Aiguilleur

Aiguilleur surveille vos messages Slack, vos mails Outlook, vos conversations Teams et vos réunions, repère ce qui demande une réponse et vous la prépare en brouillon. Vous relisez, vous corrigez si besoin, vous envoyez. Il n'envoie jamais rien à votre place.

Ce dépôt ne contient que les fichiers d'installation.

**Télécharger la dernière version : [pour Mac](https://github.com/atecna/aiguilleur-releases/releases/latest/download/Aiguilleur-mac.dmg) · [pour Windows](https://github.com/atecna/aiguilleur-releases/releases/latest/download/Aiguilleur-windows-setup.exe)**

## Sommaire

- [Installer sur Mac](#installer-sur-mac)
- [Installer sur Windows](#installer-sur-windows)
- [La première ouverture](#la-première-ouverture)
- [Mises à jour](#mises-à-jour)
- [Désinstaller](#désinstaller)
- [Un problème ?](#un-problème-)

## Avant de commencer

- Un Mac (puce Apple ou Intel) ou un PC sous Windows 10 ou 11.
- Votre compte Claude (celui d'Atecna). Vous vous y connecterez pendant l'installation.
- Un compte GitHub, si vous voulez qu'Aiguilleur crée un dépôt pour chaque nouveau projet. Ce n'est pas obligatoire pour démarrer.

Aucun droit d'administrateur n'est nécessaire, et vous n'aurez rien à taper.

## Installer sur Mac

1. **[Téléchargez Aiguilleur pour Mac](https://github.com/atecna/aiguilleur-releases/releases/latest/download/Aiguilleur-mac.dmg)**.
2. Ouvrez le fichier téléchargé. Dans la fenêtre qui s'affiche, faites glisser **Aiguilleur** sur le dossier **Applications**.
3. Ouvrez **Aiguilleur** depuis le dossier Applications (ou le Launchpad).

### Si macOS refuse de l'ouvrir

Aiguilleur n'est pas encore signé par Apple. Au premier lancement, macOS affiche donc un avertissement : « Apple ne peut pas vérifier qu'il ne contient pas de logiciel malveillant ». C'est normal, et il suffit de l'autoriser une fois :

1. Cliquez sur **Terminé** dans l'avertissement.
2. Ouvrez **Réglages Système**, puis **Confidentialité et sécurité**.
3. Descendez jusqu'à la ligne « Aiguilleur a été bloqué », cliquez sur **Ouvrir quand même**, puis confirmez avec votre mot de passe ou Touch ID.

Si macOS indique plutôt que l'application **« est endommagée »**, elle ne l'est pas : c'est la même protection. Ouvrez l'application **Terminal**, collez la ligne ci-dessous, appuyez sur Entrée, puis relancez Aiguilleur :

```
xattr -dr com.apple.quarantine /Applications/Aiguilleur.app
```

## Installer sur Windows

Aiguilleur n'est pas encore signé : Edge, puis Windows, vous demandent donc de confirmer que vous lui faites confiance. Voici chaque écran, dans l'ordre.

1. **[Téléchargez Aiguilleur pour Windows](https://github.com/atecna/aiguilleur-releases/releases/latest/download/Aiguilleur-windows-setup.exe)**. Edge prévient que le fichier « n'est pas fréquemment téléchargé ».

   ![Avertissement d'Edge sur le téléchargement](docs/installation-windows/1-avertissement-edge.png)

2. Passez la souris sur la ligne du téléchargement, cliquez sur **…** puis sur **Conserver**.

   ![Menu « … » du téléchargement, option Conserver](docs/installation-windows/2-conserver.png)

3. Edge vous demande de vérifier que vous faites confiance au fichier. Cliquez sur la petite flèche à droite de **Supprimer**, puis sur **Conserver quand même**.

   ![Edge demande de vérifier le fichier](docs/installation-windows/3-smartscreen-edge.png)

   ![Option Conserver quand même](docs/installation-windows/4-conserver-quand-meme.png)

4. Ouvrez le fichier téléchargé. Windows affiche « Windows a protégé votre ordinateur » : cliquez sur **Informations complémentaires**, puis sur **Exécuter quand même**.

   ![Windows a protégé votre ordinateur](docs/installation-windows/5-smartscreen-windows.png)

   ![Bouton Exécuter quand même](docs/installation-windows/6-executer-quand-meme.png)

5. Suivez l'installation : **Next**, **Next** (le dossier proposé convient), puis **Finish**. Aiguilleur s'installe pour votre seule session, sans droit d'administrateur.

   ![Accueil de l'installation](docs/installation-windows/7-installeur-accueil.png)

   ![Dossier d'installation](docs/installation-windows/8-installeur-dossier.png)

   ![Fin de l'installation](docs/installation-windows/9-installeur-fin.png)

6. Aiguilleur se lance. Cliquez sur **Commencer** et laissez-vous guider (voir [La première ouverture](#la-première-ouverture)).

   ![Premier lancement d'Aiguilleur](docs/installation-windows/10-premier-lancement.png)

### Si Windows refuse d'ouvrir le fichier

Si Windows répond « Windows ne parvient pas à accéder au périphérique, au chemin d'accès ou au fichier spécifié » :

1. Dans le dossier **Téléchargements**, faites un clic droit sur `Aiguilleur-windows-setup.exe`, puis **Propriétés**. En bas de l'onglet **Général**, cochez **Débloquer**, cliquez sur **OK**, puis relancez le fichier.

   ![Case Débloquer dans les propriétés du fichier](docs/installation-windows/debloquer.png)

2. Si ça ne suffit pas, ouvrez **Sécurité Windows**, puis **Protection contre les virus et menaces** et **Historique de protection**. Si le fichier y apparaît en quarantaine, restaurez-le ou autorisez-le.
3. Si rien ne passe, c'est la configuration de votre poste qui bloque les logiciels non signés : demandez au support informatique de l'autoriser.

## La première ouverture

Aiguilleur vous guide pas à pas, en cinq minutes environ :

1. **Claude.** Aiguilleur installe ce dont il a besoin (environ une minute). Sous Windows, il installe aussi Git, un composant gratuit : si Windows demande une autorisation, acceptez.
2. **Votre compte Claude.** Une page s'ouvre dans votre navigateur : connectez-vous, puis revenez dans Aiguilleur.
3. **Vous et votre dossier.** Choisissez votre dossier de travail, celui où les documents de chaque client seront rangés.
4. **Ce que Claude peut lire.** Aiguilleur vérifie à quels services Claude a accès (Slack, Outlook, Teams, agenda…). Aucun message n'est lu à cette étape.
5. **Un premier coup d'œil.** Aiguilleur parcourt vos messages récents et range ce qui vous attend. Comptez une à trois minutes. Rien n'est envoyé.

Si un service n'apparaît pas comme connecté, branchez-le dans votre compte Claude, puis revenez dans Aiguilleur.

## Mises à jour

Aiguilleur vérifie lui-même s'il existe une nouvelle version et la télécharge en arrière-plan. Une fenêtre vous présente alors ses nouveautés : il ne reste qu'à redémarrer l'application, au moment qui vous convient. L'historique des versions est sur la [page des versions](https://github.com/atecna/aiguilleur-releases/releases).

## Désinstaller

- **Mac** : faites glisser Aiguilleur du dossier Applications vers la corbeille.
- **Windows** : **Paramètres** > **Applications** > **Applications installées** > **Aiguilleur** > **Désinstaller**.

## Un problème ?

Écrivez à Florian Chevallier sur Slack, avec une capture de l'écran qui pose problème.
