# WebApps-Projekt

## Ziele

*   Bewässerung der Pflanzen während dem Urlaub (ansonsten per Hand)
*   Pflanze muss individuell versorgt werden (siehe Problem Basilikum - Kaktus)
*   Arduino, Server müssen nur 1x in Betrieb genommen werden. Nachfolgende Änderungen werden
    alle mittels der App gemacht
*   App muss internationalisiert sein <https://github.com/AlexanderZaytsev/react-native-i18n>

## Todos

*   React Native einarbeiten
*   Entwicklungsumgebung React Native (mit Linter)

## User-Stories

*   sehen, welche Pflanze Wasser braucht
*   Pflanze gießen
*   Server per App hinzufügen (Adresse) + Passwort
*   Pflanze hinzufügen
    -   Name
    -   Bild
    -   Trockenheitsschwellwert
    -   Hallo, ich habe gerade einen Pflanzensensor über Port x angesteckt
    -   Steht bei so und soviel Grad
*   Benachrichtigung, falls Pflanze zu trocken
*   Server und App müssen Basic Authentication nutzen. Kein Fremder gießt meinen Garten.
*   Die vom Nutzer bereitgestellten Daten für den Server etc. werden auf dem Gerät gespeichert
*   Optional:
    -   Diagramm bzgl. Trockenheitsverlauf der Pflanze
    -   Server-App-Kommunikation via HTTPS (Low-Low-Prio)
    -   Push-Nachricht ala: Hey Dodo, Tobi hat gerade die Pflanzen gegossen
    -   Browsable-API: Ist soweit ich weiß standardmäßig bei Django dabei
    -   React Native Aufrufe könnte man via Swagger generieren
    -   (Arduino per App hinzufügen (lokale Adresse)

## React Native App

### Setting up Android environment
1.  Install Android-SDK and Hardware Acceleration

  ```bash
  brew install android-sdk
  brew install Caskroom/cask/intel-haxm
  ```

2.  Set environment variables (to persist put it in ~/.bash_profile (Mac))
  
  ```bash
  export ANDROID_HOME=/usr/local/Cellar/android-sdk/<version>/
  export PATH=${PATH}:${ANDROID_HOME}/tools
  ```

3.  Download Android dependencies using Android SDK Manager
    1.  Start Android SDK Manager with the following command

      ```bash
      android
      ```

    2.  Tick and download the following entries:
        *   SDK Platform (Android 5.1.1)
        *   Intel x86 Atom_64 System Image (Android 5.1.1)
        *   Android Support Repository (Extras)
        *   Android SDK Build-Tools 23.0.1 (Tools)
4.  Create and start a virtual device
    1.  Open Android Virtual Device Manager (AVD)

      ```bash
      android avd
      ```

    2.  Create a device choosing target 5.1.1 and the downloaded system Image
    3.  Start device
5.  Start the app

  ```bash
  react-native android # only for first start
  react-native run-android
  ```

### Libraries
*   i18n: Internationalisierung (<https://github.com/AlexanderZaytsev/react-native-i18n>)
*   tbd: Storage
*   react-native-push-notification: Push Notifications (<https://github.com/zo0r/react-native-push-notification>)

## Weitere Architekturkomponenten

### Server

*   kommuniziert mit App
*   fragt in regelmäßigen Intervallen (z.B. 1h) Trockenheitswerte ab
*   Kann Pflanzenbewässerung übernehmen

#### Frameworks

*   Django
*   Celery für Background-Jobs

#### REST-API

Die Basis-URL für jeden Aufruf ist ``<host>/api/v1/``.

| Typ    | URL                                                      | Beschreibung                                       |
|--------|----------------------------------------------------------|----------------------------------------------------|
| GET    | controller/{controllerID}/                               | Validierung der ID des Microcontrollers            |
| GET    | controller/{controllerID}/plant/                         | Alle Pflanzen des Microcontrollers                 |
| POST   | controller/{controllerID}/plant/                         | Erstellung einer neuen Pflanze                     |
| GET    | controller/{controllerID}/plant/{plantID}                | Alle Informationen zu spezifischer Pflanze         |
| PUT    | controller/{controllerID>/plant/{plantID}                | Updaten einer existierenden Pflanze                |
| DELETE | controller/{controllerID}/plant/{plantID}/               | Löschen einer Pflanze                              |
| GET    | controller/{controllerID}/plant/{plantID}/moisture       | Alle Feuchtigkeitswerte einer Pflanze              |
| POST   | controller/{controllerID}/plant/{plantID}/water/{amount} | Bewässerung einer Pflanze mit Menge in Millilitern |

#### Async Methoden

*   Pflanze gießen

#### Background Jobs

*   Regelmäßig Trockenheitswerte zu Pflanzen abfragen

### Arduino
*   Kommuniktion via mqtt (Doku tbd)

## JSONs

### MicroController (zur Erstellung)

| Field             | Datatype | Comment |
|-------------------|----------|---------|
| id                |          |         |

### Plant
| Field             | Datatype | Comment |
|-------------------|----------|---------|
| id                |          | ID of plant in database |
| name              | String   | Name of the plant given by user |
| pin               | Integer  | Pin of moisture sensor on the Arduino |
| latestMoistureValue| Float   | Latest value of moisture which was sent by the microcontroller |
| moistureThreshold | Integer  | Threshold for moisture, which defines when the plant is too dry |

### MoistureValue
| Field             | Datatype | Comment |
|-------------------|----------|---------|
| id                |          | ID of measured value in db |
| date              |          | date when the value was taken |
| value             | Integer  | measured value itself |

## Fragen

*   Findet Server Arduino von alleine? Oder gibt man in der App die Adresse an?
*   Pflanze aus Datenbank löschen oder inaktiv setzen?
*   Testing?
*   Finde ein gezieltes Abfragen von Trockenheitswerten via App nicht nötig, da die ja eh
    regelmäßig abgefragt werden und das dann für mich keinen wirklich Mehrwert hat, falls man Zwischenwerte hat
