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

### Libraries
* i18n: Internationalisierung (<https://github.com/AlexanderZaytsev/react-native-i18n>)
* tbd: Storage
* react-native-push-notification: Push Notifications (<https://github.com/zo0r/react-native-push-notification>)

## Weitere Architekturkomponenten

### Server

*   kommuniziert mit App
*   fragt in regelmäßigen Intervallen (z.B. 1h) Trockenheitswerte ab
*   Kann Pflanzenbewässerung übernehmen

#### Frameworks

*   Django
*   Celery für Background-Jobs

#### REST-API

*   `POST WateringOfThings/microController`: Erstellt Microcontroller
*   `GET WateringOfThings/microController/{controllerID}/plant`: Gibt alle Pflanzen zurück
*   `GET WateringOfThings/microController/{controllerID}/plant/{id}`: Gibt diese eine Pflanze zurück
*   `POST WateringOfThings/microController/{controllerID}/plant:` Neue Pflanze erstellen
*   `DELETE WateringOfThings/microController/{controllerID}/plant/{id}`: Löscht Pflanze
*   `POST WateringOfThings/microController/{controllerID}/plant/{id}/water/{waterAmount}`: Gießt Pflanze
*   `GET WateringOfThings/microController/{controllerID}/plant/{id}/moisture`: Gibt alle Feuchtigkeitswerte der
     Pflanze zurück

#### Async Methoden

*   Pflanze gießen

#### Background Jobs

*   Regelmäßig Trockenheitswerte zu Pflanzen abfragen

### Arduino
*   REST-Methoden
    -   `GET plants?params={pinOfPlant}`: Rufe Trockenwert der Pflanze ab
    -   `GET activateSensors`: Aktiviere Trockenheitssensoren
    -   `GET moveServoTo?params={degree}`: Bewegt den Schlauch um so und so viel Grad
    -   `GET water?params={timespan}`: Schaltet Pumpe für den Intervall an

## JSONs

### MicroController (zur Erstellung)
| Field             | Datatype | Comment |
|-------------------|----------|---------|
| id                |          | ID of plant in database |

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
