[[English](MIDI-playback-on-Mac-OS-X), [français](Playback-MIDI-sous-Mac-OS-X), [italiano](Riproduzione-MIDI-in-Mac-OS-X)]


Frescobaldi peut jouer les fichiers MIDI, mais uniquement en envoyer la sortie vers un synthétiseur.
Si vous n’avez pas de synthétiseur matériel, vous aurez besoin d’un synthétiseur logiciel.

La solution la plus simple est de télécharger et installer [SimpleSynth](http://notahat.com/simplesynth/) (malgré l’avertissement sur la page web, ceci fonctionne parfaitement sous OS X Mountain Lion).

Une solution plus puissante est basée sur FluidSynth.
Il peut être installé sous Mac OS X via les gestionnaires de paquets [Homebrew](http://brew.sh/) et [MacPorts](https://www.macports.org/): si vous n’avez encore installé aucun des deux, vous devrez en choisir un et l’installer.

1. Installez FluidSynth en entrant dans le Terminal `brew install fluid-synth` (Homebrew) ou `sudo port install fluidsynth` (MacPorts).
2. Téléchargez et installez [Qsynth](http://sourceforge.net/projects/qsynth), une interface pour FluidSynth.
3. Ouvrez Qsynth, cliquez sur “Setup...” et réglez les options suivantes :
 * onglet “MIDI” : réglez “MIDI Driver” sur “coremidi”,
 * onglet “Audio” : réglez “Audio Driver” sur “coreaudio”, “Buffer Size” sur “256” et “Audio Device” sur “default”,
 * onglet “Soundfonts” : “Open...” un SoundFont de votre choix (p. ex. vous pouvez télécharger un des SoundFonts listés sur [cette page du manuel de MuseScore](http://musescore.org/en/handbook/soundfont)).

Lorsque vous voulez jouer le fichier MIDI depuis Frescobaldi, vous devez avoir démarré SimpleSynth ou Qsynth et sélectionner le port MIDI correspondant dans les réglages de Frescobaldi.
Le port correct est automatiquement sélectionné su vous démarrez SimpleSynth ou Qsynth avant Frescobaldi.