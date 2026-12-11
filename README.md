# Todo App

Application Android native de gestion de tâches, écrite en Java. Ce guide explique comment ouvrir le projet, le lancer dans Android Studio et comprendre son organisation.

## Démarrage rapide

1. Dans Android Studio, choisissez **File > Open** et sélectionnez le dossier racine `TodoApp` (celui qui contient `settings.gradle` et `app/`). N’ouvrez pas uniquement le sous-dossier `app`.
2. Attendez la synchronisation Gradle. Si Android Studio demande le SDK, installez Android SDK Platform 35 et Android SDK Build-Tools 35.0.0 depuis **Tools > SDK Manager**.
3. Ouvrez **Device Manager** et démarrez l’appareil virtuel `TodoApp_Phone`. Il est déjà créé sur l’ordinateur utilisé pour ce projet. Sur un autre ordinateur, créez un téléphone Pixel avec une image système Android 15 (API 35), Google APIs, x86_64.
4. Sélectionnez la configuration **app**, choisissez l’émulateur comme appareil, puis cliquez sur **Run**.

Au premier lancement, l’application crée sa base SQLite et ajoute trois tâches d’exemple. Ces exemples ne sont insérés qu’à la création initiale de la base.

## Prérequis

- Android Studio avec son JDK intégré (JBR).
- Android SDK Platform 35 et Android SDK Build-Tools 35.0.0.
- Pour l’émulateur : Android Emulator et Android SDK Platform-Tools.
- Une connexion Internet peut être nécessaire lors de la première synchronisation, afin que Gradle télécharge les outils ou plugins manquants.

Le projet utilise le Gradle Wrapper 8.12 et le plugin Android Gradle 8.7.3. L’application déclare Android 6.0 (API 23) comme version minimale, et compile/cible l’API 35.

## Compiler et créer un APK

Depuis PowerShell, placez-vous dans le dossier racine du projet puis lancez :

```powershell
.\gradlew.bat assembleDebug
```

L’APK de débogage est créé ici :

```text
app\build\outputs\apk\debug\app-debug.apk
```

Depuis Android Studio, le même APK peut être généré avec **Build > Build Bundle(s) / APK(s) > Build APK(s)**. Cet APK sert aux essais et au développement. Une diffusion publique demande une version de production signée.

## Fonctionnalités

- **Liste des tâches** : affiche le nombre total et le nombre de tâches terminées, ainsi qu’un état vide lorsque la liste est vide.
- **Ajout rapide** : crée une tâche à partir d’un titre et lui attribue le statut « À faire ».
- **Ajout et modification** : permet de saisir un titre obligatoire, une description, une échéance via le calendrier Android et un statut.
- **Détail** : affiche toutes les informations d’une tâche et donne accès à sa modification ou à sa suppression.
- **Suivi du statut** : la case à cocher marque une tâche comme terminée ou la remet « En cours ».
- **Suppression** : une confirmation est demandée avant d’effacer une tâche.
- **Tri** : les tâches non terminées apparaissent avant les tâches terminées. Parmi elles, les échéances sont classées par date et les tâches sans date viennent ensuite.

## Comment le projet fonctionne

L’interface est construite directement en Java avec des composants Android (`LinearLayout`, `ScrollView`, `TextView`, `EditText`, `Spinner`, `CheckBox`, etc.). Il n’y a pas de fichiers de mise en page XML. L’activité principale se trouve dans `app/src/main/java/fr/todoapp/app/MainActivity.java`.

La classe `MainActivity` gère trois vues :

- `showList()` construit la liste et les statistiques.
- `detail(id)` affiche une tâche et ses actions.
- `editor(id)` affiche le formulaire de création ou de modification.

La classe interne `Store`, basée sur `SQLiteOpenHelper`, crée et ouvre la base locale `tasks.db`. La table `tasks` contient :

| Champ | Contenu |
| --- | --- |
| `id` | Identifiant unique auto-incrémenté |
| `title` | Titre obligatoire |
| `description` | Description facultative |
| `due` | Échéance au format `jj/MM/aaaa`, ou vide |
| `status` | `À faire`, `En cours` ou `Terminée` |

Les ajouts utilisent `INSERT`, les modifications utilisent `UPDATE` et les suppressions utilisent `DELETE`. La liste et les compteurs sont relus depuis SQLite. Les dates sont stockées au format jour/mois/année ; la requête de tri les convertit en année/mois/jour afin de les classer dans l’ordre chronologique.

Les données restent dans le stockage privé de l’application sur l’appareil. Le projet ne comporte ni compte utilisateur, ni serveur, ni synchronisation cloud.

## Structure des fichiers

```text
TodoApp/
├── app/
│   ├── build.gradle                 # Réglages SDK et identifiant de l'application
│   └── src/main/
│       ├── AndroidManifest.xml      # Déclaration de l'application et écran de lancement
│       └── java/fr/todoapp/app/
│           └── MainActivity.java    # Écrans, actions et stockage SQLite
├── gradle/wrapper/                  # Configuration du Gradle Wrapper
├── build.gradle                     # Plugin Android Gradle
├── gradle.properties                # Options Gradle et AndroidX
├── gradlew.bat                      # Wrapper pour Windows
├── settings.gradle                  # Module :app et dépôts Gradle
└── README.md                        # Ce guide
```

`local.properties` indique où se trouve le SDK Android sur un ordinateur donné. Ce fichier contient un chemin local ; ne remplacez pas ce chemin par celui d’un autre ordinateur. Dans Android Studio, vérifiez plutôt le SDK configuré sur votre poste.

## Réglages Android importants

- Identifiant de l’application : `fr.todoapp.app`.
- `minSdk` : 23.
- `compileSdk` et `targetSdk` : 35.
- `versionCode` : 1 ; `versionName` : 1.0.
- Point d’entrée : `MainActivity`, déclarée dans le manifeste comme activité de lancement.
- Aucune dépendance tierce supplémentaire n’est nécessaire à l’exécution de l’application.

## Dépannage

### « Unable to continue until an Android SDK is specified »

Dans **Tools > SDK Manager**, vérifiez l’emplacement du SDK et installez la plateforme Android 35 ainsi que Build-Tools 35.0.0. Vérifiez également que le projet ouvert est bien le dossier racine contenant `settings.gradle`, puis relancez la synchronisation Gradle.

### Aucun appareil n’apparaît dans la barre d’outils

Ouvrez **Tools > Device Manager** et démarrez `TodoApp_Phone`. Si cet appareil n’existe pas, créez-en un avec une image système Android 15 (API 35). L’image système et l’appareil virtuel sont installés localement et ne sont pas inclus dans les fichiers du projet.

### La compilation affiche des avertissements Java

La compilation peut signaler que le niveau source/cible Java 8 est ancien ou que certaines API Android sont dépréciées. Ces avertissements ne bloquent pas la génération de l’APK si Gradle termine par `BUILD SUCCESSFUL`.

## État vérifié

La compilation `assembleDebug` a réussi. L’APK a été installé et l’écran principal a été ouvert sur l’émulateur Pixel 6 sous Android 15 (API 35). Le projet ne contient pas encore de tests automatisés.
