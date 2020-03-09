[[English](MIDI-playback-on-Mac-OS-X), [français](Playback-MIDI-sous-Mac-OS-X), [italiano](Riproduzione-MIDI-in-Mac-OS-X)]


Frescobaldi può riprodurre i file MIDI, ma solo inviando l’output a un sintetizzatore.
Se non hai un sintetizzatore hardware, ti servirà un sintetizzatore software.

La soluzione più semplice è scaricare e installare [SimpleSynth](http://notahat.com/simplesynth/) (nonostante l’avvertenza nella pagina web, funziona perfettamente in tutte le versioni di Mac OS X; è [disponibile](https://github.com/notahat/simplesynth/issues/4#issuecomment-571359975) anche una versione a 64 bit per macOS 10.15 Catalina).

Una soluzione più avanzata è basata su [FluidSynth](http://www.fluidsynth.org).
Può essere installato in Mac OS X usando il gestore di pacchetti [MacPorts](https://www.macports.org/) (se usi Homebrew vedi sotto).

1. Installa FluidSynth inserendo `sudo port install fluidsynth` nel Terminale.
2. Installa [Qsynth](https://qsynth.sourceforge.io), un’interfaccia grafica per FluidSynth, inserendo `sudo port install qsynth` nel Terminale (l’applicazione è installata in `/Applicazioni/MacPorts`).
3. Apri Qsynth, clicca su “Setup...” e imposta le opzioni seguenti:
   * scheda “MIDI”: imposta “MIDI Driver” a “coremidi”,
   * scheda “Audio”: imposta “Audio Driver” a “coreaudio”, “Buffer Size” a “256” e “Audio Device” a “default”,
   * scheda “Soundfonts”: clicca su “Open...” e seleziona un SoundFont a tua scelta: per esempio puoi installare uno dei SoundFont disponibili in MacPorts (`generaluser-soundfont` o `fluid-soundfont`; usa `port contents <nome del port>` per vedere dove sono installati i file sf2) oppure puoi scaricare uno di quelli elencati in [questa pagina del manuale di MuseScore](http://musescore.org/it/manuale/librerie-di-suoni)).

_Puoi installare FluidSynth anche usando il gestore di pacchetti [Homebrew](http://brew.sh/) (con `brew install fluid-synth`).
Tuttavia, Qsynth non è disponibile in Homebrew e l’ultima versione rilasciata per Mac reperibile da [Qsynth](http://sourceforge.net/projects/qsynth) è obsoleta (versione 0.3.6, mentre la versione attuale di Qsynth è 0.6.1) ed è solamente a 32 bit (per cui non funziona in macOS 10.15 Catalina).
Se usi Homebrew puoi provare a [compilare e installare Qsynth a mano](https://qsynth.sourceforge.io/qsynth-index.html#Installation) (se ci riesci, considera di contribuire a Homebrew preparando una formula per Qsynth) o puoi eseguire FluidSynth direttamente dalla riga di comando._

Quando vuoi riprodurre un file MIDI da Frescobaldi, SimpleSynth o Qsynth/FluidSynth deve essere avviato e devi scegliere la porta MIDI corretta nelle preferenze di Frescobaldi.
Solitamente, se avvii SimpleSynth o Qsynth/FluidSynth prima di avviare Frescobaldi la porta corretta è scelta automaticamente.