<p align="center">
  <img src="assets/rezolink-logo.gif" width="160" alt="Logo Rezolink">
</p>

<h1 align="center">Rezolink</h1>

<p align="center">
  <b>La classe numérique, sans Internet.</b><br>
  Un PC crée l'espace de la classe, les élèves le rejoignent sur le Wi-Fi local.
</p>

<p align="center">
  <a href="https://github.com/SamKader/rezolink/releases/latest"><b>⬇ Télécharger la dernière version</b></a>
  &nbsp;·&nbsp; Windows · Android · Linux
</p>

---

## Pourquoi Rezolink ?

Dans beaucoup de salles de classe, Internet est absent, lent ou trop cher. Rezolink fonctionne **entièrement en réseau local** : le PC de l'enseignant devient le point central de la classe, sans serveur, sans abonnement et sans compte en ligne. Les données ne quittent jamais la salle.

## Fonctionnalités

- **Espaces** : l'enseignant crée un espace sur son PC ; les élèves le rejoignent en scannant un QR code, depuis la liste des espaces à proximité ou avec un code.
- **Messages** et **annonces** à toute la classe.
- **Fichiers** : supports de cours et partage de documents dans les deux sens.
- **Devoirs** : publication, remise par les élèves, suivi.
- **Quiz en direct**, corrigés automatiquement, avec classement en temps réel.
- **Présence** : qui est connecté, export de la feuille de présence.
- **Sauvegarde** de l'espace dans un fichier, pour le restaurer ou changer de PC.
- **Confidentialité** : échanges chiffrés entre les appareils des élèves et le PC de l'enseignant, données gardées sur les appareils de la classe.
- Fonctionne aussi avec le **point d'accès Wi-Fi partagé par le PC**, quand la salle n'a pas de routeur.
- Interface en **français** et en **anglais**.

## Installation

Téléchargez les fichiers depuis la page [Releases](https://github.com/SamKader/rezolink/releases/latest).

| Système | Fichier | Installation |
|---|---|---|
| **Windows 10 / 11** (64 bits) | `Rezolink-<version>-windows-x64-setup.exe` | Lancez l'installateur. Version sans installation : le `.zip` portable. |
| **Android** | `Rezolink-<version>-android.apk` | Ouvrez le fichier sur le téléphone et autorisez l'installation d'applications de cette source. |
| **Linux** (Ubuntu 22.04+, Debian 12+, Mint, 64 bits) | `rezolink_<version>_amd64.deb` | `sudo apt install ./rezolink_<version>_amd64.deb` |

Fichiers Android plus légers : `…-arm64-v8a.apk` pour les téléphones récents, `…-armeabi-v7a.apk` pour les anciens.

### Windows : « Windows a protégé votre ordinateur »

L'installateur n'est pas encore signé par un certificat commercial : Windows SmartScreen peut afficher cet avertissement au premier lancement. Cliquez sur **Informations complémentaires**, puis **Exécuter quand même**. Avant cela, vérifiez que le fichier est bien l'original (ci-dessous).

### Vérifier qu'un fichier est l'original

Chaque version publie `SHA256SUMS.txt`, l'empreinte de chaque fichier. Un fichier reçu par clé USB ou téléchargé ailleurs doit avoir exactement la même empreinte :

```powershell
# Windows (PowerShell)
Get-FileHash .\Rezolink-1.2.0-windows-x64-setup.exe
```

```bash
# Linux
sha256sum -c SHA256SUMS.txt --ignore-missing
```

Sur Android, l'application est signée par la clé de l'auteur : une mise à jour qui ne vient pas de lui est refusée par le téléphone.

## Premiers pas

1. **Enseignant** : installez Rezolink sur le PC, branchez-le au Wi-Fi de la salle (ou activez son point d'accès), puis **Créer un espace**.
2. **Élèves** : branchés sur le même Wi-Fi, ouvrez Rezolink, **Rejoindre un espace**, puis scannez le QR code affiché par l'enseignant.
3. Au premier lancement sur le PC, autorisez Rezolink dans le pare-feu Windows (l'installateur le fait pour vous ; sinon, Réglages > Pare-feu Windows).

En cas de problème au démarrage, Rezolink propose de **réparer** ses données (Réglages > Réparer Rezolink).

## Configuration requise

- Un réseau local commun : Wi-Fi de la salle, ou point d'accès partagé par le PC de l'enseignant (jusqu'à 8 appareils avec celui de Windows).
- Aucune connexion Internet.
- Le PC de l'enseignant doit rester allumé et Rezolink ouvert pendant la séance.

## Signaler un problème

Ouvrez une [issue](https://github.com/SamKader/rezolink/issues) en indiquant la version de Rezolink (À propos), le système (Windows, Android, Linux) et ce qui s'est passé.

## Licence

Rezolink est un **logiciel propriétaire gratuit** : son utilisation est libre et gratuite, y compris dans les écoles, mais il est interdit de le modifier, de le revendre ou de le redistribuer hors de votre établissement. Voir [LICENSE](LICENSE).

Les composants tiers (Flutter, bibliothèques Dart et Rust, polices) restent sous leurs propres licences, consultables dans l'application : À propos > Licences.

© 2026 Hassane Samandoulgou

---

<details>
<summary><b>English</b></summary>

**Rezolink — the digital classroom, no Internet needed.** The teacher's PC creates the class space; students join over the local Wi-Fi (or the PC's own hotspot). Messages, announcements, files, assignments, live quizzes with automatic grading, attendance and space backups. Exchanges between devices and the teacher's PC are encrypted, and data stays in the classroom.

**Download** from [Releases](https://github.com/SamKader/rezolink/releases/latest): Windows installer (`.exe`) or portable `.zip`, Android `.apk`, Linux `.deb`. On Windows, SmartScreen may warn about an unrecognized app: click *More info* > *Run anyway* after checking the file against `SHA256SUMS.txt`.

**License:** free proprietary software. Free to use, including in schools; modifying, selling or redistributing outside your organization is not allowed. See [LICENSE](LICENSE).

</details>
