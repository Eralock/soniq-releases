<p align="left">
  <img src="assets/soniq-logo.png" alt="Logo Soniq" width="52" />
</p>

# Soniq

**Soniq** est une application Windows conçue pour les monteurs vidéo, sound designers et créateurs de contenu. Elle permet de rechercher, pré-écouter, convertir et organiser des effets sonores et musiques directement depuis le bureau, sans passer par un navigateur.

> Ce dépôt héberge uniquement les versions compilées et les mises à jour officielles de Soniq.

---

## Aperçu de l'interface

### Recherche, pré-écoute et forme d'onde
![Interface principale de Soniq](assets/preview-explore.png)

### Gestion de licence et déblocage Pro
![Onglet Licence dans Soniq](assets/preview-license.png)

---

## Fonctionnalités

- **Recherche multi-sources** : Freesound, Openverse Audio, sites web compatibles, flux RSS/JSON et dossiers locaux sur votre PC.
- **Catégories et filtrage rapide** : Sound Effects, Musique, Ambiances, UI / Interface, Impacts, Voix, Nature, ainsi que la création de catégories personnalisées.
- **Filtrage précis par tags** : recherche stricte par nom exact, clic sur les tags d'un son ou recherche ciblée entre guillemets (ex. `"boom"`).
- **Lecteur audio intégré** : forme d'onde interactive, réglage du volume et raccourcis clavier.
- **Export multi-formats** : conversion automatique via FFmpeg en WAV, MP3, OGG, FLAC ou MP4.
- **Glisser-déposer direct** : déposez un son téléchargé directement dans Premiere Pro, DaVinci Resolve, CapCut ou l'Explorateur Windows.
- **Lecture des métadonnées locales** : durée réelle, fréquence d'échantillonnage, canaux et débit lus directement depuis vos fichiers (WAV, MP3, FLAC, OGG, M4A).

---

## Version Gratuite vs Soniq Pro

| Fonctionnalité | Gratuit | Pro |
| :--- | :---: | :---: |
| Recherche et pré-écoute avec forme d'onde | Oui | Oui |
| Téléchargement et conversion simple | Oui | Oui |
| Favoris et catégories rapides | Oui | Oui |
| Glisser-déposer vers logiciel de montage | Oui | Oui |
| Téléchargement par lot (Batch) | - | Oui |
| Normalisation audio automatique (-14 LUFS) | - | Oui |
| Historique complet des téléchargements | - | Oui |
| Collections et dossiers de favoris | - | Oui |
| Ajout de sources audio personnalisées | - | Oui |

L'activation de **Soniq Pro** se fait hors ligne depuis **Paramètres → Licence** à l'aide d'une clé signée `SONIQ-...`.

---

## Installation et mises à jour

1. Rendez-vous dans l'onglet **[Releases](../../releases)** à droite de cette page.
2. Téléchargez la dernière version (`Soniq-1.0.0-portable.exe` ou l'installeur Windows).
3. Pour activer les mises à jour automatiques dans l'application :
   - Ouvrez **Paramètres → Général**
   - Renseignez `Eralock/soniq-releases` dans **Source de mise à jour**
   - Cliquez sur **Vérifier les mises à jour** dans **Paramètres → Crédits**

### Avertissement Windows SmartScreen

Soniq est compilé indépendamment sans certificat payant Microsoft Authenticode. Au premier lancement, Windows Defender SmartScreen peut afficher un écran *« Windows a protégé votre PC »*. Cliquez simplement sur **Informations complémentaires** puis **Exécuter quand même**.

---

## Crédits

Développé par **Eralock**.
