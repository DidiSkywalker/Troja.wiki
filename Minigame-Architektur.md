# Minigame Architektur

## Anforderungen
Minigames sollen archäologische Ausgrabungen simulieren, um vom Grundriss eines Gebäudes/Distrikts, eine Rekonstruktion wieder aufzubauen.
Es sollen verschiedene Minigames möglich sein, pro Gebäude/Distrikt spezifisch wählbar. Die Minigames sollen in einem Overlay UI angezeigt und gespielt werden. Nach erfolgreichem Abschließen, soll sich ein Artefakt freischalten, das Tagebuch dazu öffnen, und das Gebäude wieder aufbauen.

## Minigames
Minigames werden, in einer eigenen Szene, als 2D Spiel umgesetzt. Die Kamera einer Minigame Szene rendert dabei auf eine Render Texture (`Materials/2DTexture`), welche dann im UI gezeigt wird.

## Event System
Um direkte Kopplung zwischen Szenen und verschiedensten Systemen zu meiden, wird ein Event-System basierend auf `ScriptableObject`s verwenden. Angelehnt am Unity Open Project 1 ([Video](https://www.youtube.com/watch?v=WLDgtRNK2VE), [Repo](https://github.com/UnityTechnologies/open-project-1/tree/devlogs/2-scriptable-objects)).
Dafür werden Eventchannel in `Assets/Scripts/Events/Channels` implementiert, und können dann für spezifische Events als Asset instantiiert werden.

Zum Beispiel: `VoidEventChannelSO` implementiert einen Eventchannel für Events ohne Parameter. Eine instantiierung davon ist `Assets/Events/MinigameUIExitEvent_Channel`. Das Minigame UI feuert ein Event in diesem Channel, wenn der 'X' Button geklickt wird.  
Ein anderes System, zum Beispiel der `MinigameSceneLoader` kann dann mit einem `VoidEventListener` Komponent auf den `MinigameUIExitEvent_Channel` hören, und darauf reagieren. In diesem Fall damit, dass er die geladene Minigame Szene entlädt.

### Liste der Events
| Event | Beschreibung | Channel | Quelle | Konsumenten |
|-------|--------------|---------|--------|-------------|
| LaunchMinigameEvent | Aufruf, ein bestimmtes Minigame zu starten | MinigameEventChannel | Building | MinigameSceneLoader, MinigameUI, MinigameStateManager |
| MinigameSceneUnloadedEvent | Benachrichtigung, dass eine Minigame Szene entladen wurde | VoidEventChannel | MinigameSceneLoader | MinigameStateManager |
| MinigameSuccessEvent | Benachrichtigung, dass ein Minigame erfolgreich abgeschlossen wurde | MinigameEventChannel | *Minigame Scripts* | MinigameUI, MinigameSceneLoader |
| MinigameUIExitEvent | Benachrichtigung, dass der Benutzer das Minigame UI geschlossen hat | VoidEventChannel | MinigameUI | MinigameSceneLoader |

## Ein neues Minigame entwickeln
Um ein neues Minigame zu erstellen, kann man das Szenen Template `Assets/MiniGames/MinigameScene.scenetemplate` verwenden. Diese Szene speichert man dann in einem Ordner unter `Assets/MiniGames/<neuer Minigame Ordner>` ab. Darin kann man nun das gewünsche Spiel entwickeln.
Um einen Container für sonstige Infos, die Minigames in Zukunft eventuell halten müssen, zu bieten, muss noch eine `MinigameSO` Instanz generiert werden (ebenfalls im selben Ordner um alles beisammen zu halten). Das passiert über Rechtsklick im Asset Browser `Create > Minigames > Minigame`. Ins SO Asset die Referenz zur Szene ziehen, einen Namen geben und eventuelle sonstige Daten ausfüllen. Dieses SO Asset kann dann verwendet werden, um das Minigame über das `LaunchMinigameEvent` zu starten.
