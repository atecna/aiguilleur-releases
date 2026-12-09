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

1. **[Téléchargez Aiguilleur pour Windows](https://github.com/atecna/aiguilleur-releases/releases/latest/download/Aiguilleur-windows-setup.exe)**.
2. Ouvrez le fichier téléchargé.
3. Si Windows affiche « Windows a protégé votre ordinateur », cliquez sur **Informations complémentaires**, puis sur **Exécuter quand même**. Aiguilleur n'est pas encore signé, d'où cet avertissement.
4. Suivez l'installation. Aiguilleur s'installe pour votre seule session et se lance à la fin.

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
