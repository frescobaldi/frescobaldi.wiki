[[English](MIDI-playback-on-Mac-OS-X), [français](Playback-MIDI-sous-Mac-OS-X), [italiano](Riproduzione-MIDI-in-Mac-OS-X)]


Frescobaldi può riprodurre i file MIDI, ma solo inviando l’output a un sintetizzatore.
Se non hai un sintetizzatore hardware, ti servirà un sintetizzatore software.
[Di seguito](#sintetizzatori-software) puoi trovare alcune soluzioni.

Quando vuoi riprodurre un file MIDI da Frescobaldi, il sintetizzatore software deve essere avviato e devi scegliere la porta MIDI corretta nelle preferenze di Frescobaldi.
Solitamente, se avvii il sintetizzatore prima di avviare Frescobaldi la porta corretta è scelta automaticamente.


# Sintetizzatori software

## SimpleSynth

La soluzione più semplice è scaricare e installare [SimpleSynth](http://notahat.com/simplesynth/) (nonostante l’avvertenza nella pagina web, funziona perfettamente in tutte le versioni di Mac OS X; è [disponibile](https://github.com/notahat/simplesynth/issues/4#issuecomment-571359975) anche una versione a 64 bit per macOS 10.15 Catalina).

Per avviare il sintetizzatore, apri semplicemente l’applicazione.


## FluidSynth

Una soluzione più avanzata è basata su [FluidSynth](http://www.fluidsynth.org).

Installa [MacPorts](https://www.macports.org/) o [Homebrew](https://brew.sh/), se non hai già uno dei due nel tuo sistema.
Attenzione: non installarli _entrambi_ nello stesso sistema se non sai molto bene cosa stai facendo!
Al momento, se vuoi usare FluidSynth con una GUI (vedi [sotto](#qsynth)) è preferibile MacPorts.

Installa FluidSynth inserendo `sudo port install fluidsynth` (MacPorts) o `brew install fluid-synth` (Homebrew) nel Terminale.

Per usare FluidSynth devi prima procurarti un SoundFont: per esempio, puoi scaricare uno di quelli elencati in [questa pagina del manuale di MuseScore](https://musescore.org/en/handbook/soundfonts-and-sfz-files#list), oppure se usi MacPorts puoi installare un di quelli disponibili tramite esso (`generaluser-soundfont` or `fluid-soundfont`).

Ottenuto un SoundFont, per avviare FluidSynth apri il Terminale e inserisci la riga seguente:
```
fluidsynth -o midi.driver=coremidi -o audio.driver=coreaudio -o audio.coreaudio.device=default -o audio.period-size=256 /percorso/del/tuo/soundfont.sf2
```
(La posizione predefinita di MacPorts è `/opt/local/share/sounds/sf2/`.)
Questa riga imposta alcune opzioni utili; puoi trovare la lista delle opzioni disponibili nella [documentazione di FluidSynth](http://www.fluidsynth.org/api/fluidsettings.xml).

Lascia il Terminale aperto con FluidSynth in funzione finché hai bisogno di ascoltare l’output MIDI.
Per spegnere FluidSynth, inserisci `ctrl+D` al suo prompt; puoi quindi chiudere il Terminale.


### Qsynth

Se preferisci usare FluidSynth con una GUI, puoi usare [Qsynth](https://qsynth.sourceforge.io/).

Puoi installarlo con MacPorts inserendo `sudo port install qsynth` nel Terminale (l’applicazione è installata in `/Applicazioni/MacPorts`).

_Al momento Qsynth non è disponibile in Homebrew.
Puoi ottenere l’applicazione direttamente da [Qsynth](http://sourceforge.net/projects/qsynth), ma l’ultima versione rilasciata per Mac reperibile in quella pagina è obsoleta (versione 0.3.6, mentre la versione attuale di Qsynth è 0.6.1) ed è solamente a 32 bit (per cui non funziona in macOS 10.15 Catalina).
Se usi Homebrew puoi provare a [compilare e installare Qsynth a mano](https://qsynth.sourceforge.io/qsynth-index.html#Installation) (se ci riesci, considera di contribuire a Homebrew preparando una formula per Qsynth) o puoi eseguire FluidSynth direttamente dalla riga di comando._

Avendo installato sia FluidSynth sia Qsynth e essendoti procurato un SoundFont, puoi avviare il sintetizzatore aprendo l’applicazione Qsynth.
La prima volta che la usi, clicca su “Setup...” e imposta le opzioni seguenti:
* scheda “MIDI”: imposta “MIDI Driver” a “coremidi”;
* scheda “Audio”: imposta “Audio Driver” a “coreaudio”, “Buffer Size” a “256” e “Audio Device” a “default”;
* scheda “Soundfonts”: clicca su “Open...” e seleziona il SoundFont di tua scelta.
