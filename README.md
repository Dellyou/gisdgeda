# GISDGEDA : Outil d'Analyse Spatiale et Statistique

[![Version](https://img.shields.io/badge/Version-1.0-blue.svg)](https://plugins.qgis.org/plugins/gisdgeda/)
[![QGIS Minimum Version](https://img.shields.io/badge/QGIS-%3E%3D%203.0-green.svg)](https://www.qgis.org)
[![Licence](https://img.shields.io/badge/License-GPL%20v3-red.svg)](LICENSE)

## 🎯 Description du Plugin

**GISDGEDA** est un puissant plugin SIG développé spécifiquement pour le **Ministère de l'Agriculture** afin d'automatiser et de simplifier les processus d'analyse spatiale et statistique.

Ce plugin est conçu pour les utilisateurs de QGIS qui ont besoin de :

1.  **Réaliser des tirages pondérés** basés sur des critères géographiques et thématiques.
2.  **Générer des statistiques détaillées** par unité administrative (délégation).
3.  **Visualiser des graphiques** synthétiques pour une interprétation rapide des données.

## 🛠️ Fonctionnalités Principales

* **Tirages Pondérés Automatisés :** Définition de poids basés sur des attributs ou des champs pour des sélections spatiales précises.
* **Analyse Statistique par Délégation :** Calcul et agrégation d'indicateurs clés pour chaque zone administrative.
* **Génération de Graphiques :** Visualisation immédiate des résultats statistiques (histogrammes, diagrammes, etc.).
* **Exportation de Rapports :** Production de rapports analytiques prêts à l'emploi.

## 📥 Installation

### Option 1 : Via le Dépôt Officiel QGIS (Recommandée)

Le moyen le plus simple d'installer GISDGEDA est via le gestionnaire d'extensions de QGIS :

1.  Ouvrez QGIS.
2.  Allez dans le menu **Extensions** > **Installer/Gérer les extensions...**.
3.  Recherchez `GISDGEDA`.
4.  Cliquez sur **Installer l'extension**.

### Option 2 : Installation Manuelle (Développement ou Test)

1.  Clonez ce dépôt GitHub ou téléchargez le fichier ZIP :
    ```bash
    git clone [https://github.com/Dellyou/gisdgeda.git](https://github.com/Dellyou/gisdgeda.git)
    ```
2.  Copiez le dossier `gisdgeda` dans votre répertoire de plugins QGIS :
    * **Windows :** `%APPDATA%\QGIS\QGIS3\profiles\default\python\plugins`
    * **Linux/macOS :** `~/.local/share/QGIS/QGIS3/profiles/default/python/plugins`
3.  Redémarrez QGIS.
4.  Activez l'extension via le menu **Extensions** > **Installer/Gérer les extensions...**.

## 💡 Utilisation

Le plugin **GISDGEDA** est accessible via le menu **Extensions** ou par un bouton dédié dans la barre d'outils (recherchez l'icône `logo.png`).

1.  **Chargement des Données :** Assurez-vous que votre couche de délimitation des délégations et votre couche de données sont chargées dans QGIS.
2.  **Ouverture du Dialogue :** Cliquez sur l'icône du plugin pour ouvrir l'interface.
3.  **Configuration :** Suivez les étapes dans l'interface pour définir les critères de pondération et les champs statistiques à analyser.
4.  **Exécution :** Lancez le traitement pour générer les résultats et les graphiques.

*(Ajoutez ici une capture d'écran de l'interface du plugin si possible)*

## 🐛 Signaler un Bug

Si vous trouvez un bug ou souhaitez proposer une amélioration, veuillez ouvrir une "Issue" sur le dépôt GitHub :

👉 [Signaler un problème (Bug/Feature Request)](https://github.com/Dellyou/gisdgeda/issues)

## 📜 Licence

Ce plugin est distribué sous la **Licence Publique Générale GNU (GPL) version 3**.

Voir le fichier [LICENSE](LICENSE) pour plus de détails.

## 👨‍💻 Auteur et Contact

| Rôle | Nom | Contact |
| :--- | :--- | :--- |
| **Auteur** | Adel BEN YOUSSEF | [benyoussef.adel@iresa.agrinet.tn](mailto:benyoussef.adel@iresa.agrinet.tn) |
| **Profil** | Adel BEN YOUSSEF | [LinkedIn](https://www.linkedin.com/in/adelyoussefgis) |

---
