# Wie schreibe ich eine README?

## Vorbereitung
Jedes Repo muss ein README.md haben, welches
 - Projektname
 - Kunde
 - Ein Satz Kurzbeschreibung
 - notwendige Werkzeuge (Xcode, Node.js, etc.)
 - alle notwendigen Setup-Schritte
 - Dateistruktur

beschreibt. Danach darf gerne alles weitere an Dokumentation folgen.
Bei den Werkzeugen auch immer die Version mit angeben und wenn sie weniger bekannt sind, den Namen passend verlinken.

Das Setup muss auf der Kommandozeile funktionieren und darf [Homebrew](https://brew.sh/) voraussetzen. Ein Shellscript (denkt dabei daran, das macOS gerade von Bash zu zsh gewechselt hat) oder Makefile ist okay. Wenn das Projekt eh npm oder pub oder gradle erfordert, ginge auch so etwas als Setup-Tool, doch bitte keine Extra-Tools nur dafür. Denkt dabei daran, dass wir das zukünftig automatisieren wollen. Wenn credentals aus 1Password benötigt werden, bitte auch dies angeben. Denkt daran, dass Pfade möglichst relativ sein sollten und trefft keine Annahmen, wo im Dateisystem das Repo ausgecheckt wurde.

Bei der Dateistruktur darf gerne angenommen werden, dass wir wissen, wie ein Xcode, Android-Studio, Flutter-Projekt strukturiert ist, aber manchmal haben wir auch noch andere Verzeichnisse, etwa für Grafik-Assets oder weitere Dokumentation, die außerhalb des eigentlichen IDE-Projekts steht.
Der Text ist entweder komplett englisch (wenn die Möglichkeit besteht, dass wir das mit anderen teilen wollen) oder deutsch.

## Beispiel
``` markdown
# Hermes News (icnh)
A simple SwiftUI application to demonstrate best practice architecture patterns.

## Setup
Requires Xcode 11. To launch, run
    $ open hermes_news.xcodeproj

## Structure
This is a normal Xcode project.

## Documentation
We model the domain using entity objects and/or value objects. These 
objects are preferrably immutable and therefore implemented using Swift 
structs. Entity objects carry a unique identifier; value objects don't.
We access and modify those objects using services. These services can 
have state which can be observed and operations which can be executed, 
often (but not always) by the UI layer. Services are typically singletons 
and therefore implemented using Swift classes. If they have state for 
the UI layer, they are BindableObjects.
We access the server or other foreign systems via an API layer using 
boundary objects. If we exchange JSON documents via HTTP, we use an 
URLSession wrapped with Combine as Publisher and use Decodable structs 
as boundary objects which are then converted into domain objects. We 
model each section of the API as a protocol and make the Api struct to 
conform to this protocol. We can then create mock implementations of 
the same protocol.
We use Combine to deal with asynchronicity.
Ich möchte in keinem README den Text A new Flutter project. lesen und es reicht auch nicht, einfach nur das new zu löschen. (edited) 
```
