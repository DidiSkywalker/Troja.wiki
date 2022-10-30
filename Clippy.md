![grafik](https://user-images.githubusercontent.com/51510457/198897693-5d55faaa-62cf-4a47-8550-9cd1c924b5ff.png)

Unser Clippy soll den Spieler durch das Spiel führen. Dazu wird ein adaptives `GameObject `eingeführt.

Clippy kommuniziert mit den anderen Systemen via [EventChannels](https://github.com/DidiSkywalker/Troja/wiki/Event-System).

---

## Clippy Object components
![Clippy Object structure](https://user-images.githubusercontent.com/51510457/198894873-5e546990-21e9-45bb-82fb-fe0cbfdffd6b.png)
* Clippy Base
  * Texture
  * Speech bubble
    * Text
    * Exit button

### Clippy Base
Hier wird die Transformation des Objects gehandhabt, diese Teilt sich auf in
1. Die Ausgangstransformation
2. Die [Animationen](https://github.com/DidiSkywalker/Troja/wiki/Clippy#animationen)

Zudem werden hier mit Hilfe des `ClippyBehaviourScript.cs` auch andere Einstellungen getroffen.

![ClippyBehaviourScript.cs Einstellungen](https://user-images.githubusercontent.com/51510457/198895268-fd6d911e-650a-4fd5-a0b7-bc05b1a070a4.png)

### Speech bubble
Hier wird die Textausgabe des `GameObjects` gahandhabt der Text wird hierbei von einer adaptiven Textur umrandet.

![grafik](https://user-images.githubusercontent.com/51510457/198895542-cddd1fae-8b97-4e03-aa9d-a799c5622218.png)

An der Speech bubble hängt zudem der Button um Clippy wieder verschwinden zu lassen.

---

## Animationen
Alle dynamischen Transformationen die Clippy durchführt werden durch Animationen bestimmt und in einem `Animator` verknüpft.

![Clippy Animator](https://user-images.githubusercontent.com/51510457/198896098-bbfd0dcb-7c5b-454c-b792-85491a505505.png)

Innerhalb des `Animators` wird durch `Trigger` beschrängt, wann man von Animation zu Animation wechseln kann.

![Trigger](https://user-images.githubusercontent.com/51510457/198896352-3aed51b5-df80-4f8b-84a5-a01472be7f0b.png)

### Liste der Animationen

![grafik](https://user-images.githubusercontent.com/51510457/198897481-bc5b4d7c-fedf-4e26-931b-aa44b9e93c15.png)

---

## Wie passieren Dinge?
Alle Handlungen die Clippy ausführt werden durche eine der vier Aktivitätsfunktionen gestartet. Die `recalcClippySize()` Funktion berechnet die Transformation des Clippy Objects neu.

![grafik](https://user-images.githubusercontent.com/51510457/198895947-3e625253-f870-45fa-8efb-42c9cc62fe37.png)

### clippySingleSays

Lässt Clippy eine einzelnen String in der [Speech bubble](https://github.com/DidiSkywalker/Troja/wiki/Clippy#speech_bubble) anzeigen und aktiviert die notwenige [Animation](https://github.com/DidiSkywalker/Troja/wiki/Clippy#animationen).

![grafik](https://user-images.githubusercontent.com/51510457/198897044-cf71b101-99fc-4978-8105-59ae04a0fc4e.png)

### moveClippyAnimated

Aktiviert die entsprechende [Animation](https://github.com/DidiSkywalker/Troja/wiki/Clippy#animationen).

![grafik](https://user-images.githubusercontent.com/51510457/198897211-ebf6f32b-229d-4592-a95b-a14c628e36ba.png)

### replaceClippySprite

Ändert die Textur des Clippy Objects.

![grafik](https://user-images.githubusercontent.com/51510457/198897309-dfda2a8c-7153-4aae-8aa0-d5ab03aada14.png)

### moveClippyRelative

Bewegt Clippy relativ zur Ursprungsposition.

![grafik](https://user-images.githubusercontent.com/51510457/198897358-b002480f-de00-4438-aed8-3360e8720127.png)