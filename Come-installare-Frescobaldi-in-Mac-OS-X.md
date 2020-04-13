[[English](How-to-install-Frescobaldi-on-Mac-OS-X), [français](Comment-installer-Frescobaldi-sous-Mac-OS-X), [italiano](Come-installare-Frescobaldi-in-Mac-OS-X)]

Queste istruzioni spiegano come installare Frescobaldi su Mac OS X usando MacPorts o Homebrew.
A partire dalla versione 2.17.1 sono disponibili nella pagina [Releases](https://github.com/wbsoft/frescobaldi/releases) anche le applicazioni precompilate.

**ATTENZIONE!**
_A causa di un problema nella compilazione della versione corrente, l’applicazione precompilata non include il Navigatore della documentazione e l’Anteprima SVG.
L’applicazione attualmente disponibile in Homebrew è la versione 3.1.1, che è malfunzionante; quando sarà aggiornata alla versione 3.1.2 sarà identica alla nostra applicazione precompilata (essendo un cask, vedi [sotto](#homebrew)), con la stessa limitazione.
La versione di MacPorts è pienamente funzionante.
Vedi [#1244](https://github.com/frescobaldi/frescobaldi/issues/1244) per maggiori dettagli._


# Prerequisiti

Installa [MacPorts](https://www.macports.org/) o [Homebrew](https://brew.sh/), se non hai già uno dei due nel tuo sistema.
Attenzione: non installarli _entrambi_ nello stesso sistema se non sai molto bene cosa stai facendo!

_Al momento, a causa del problema menzionato sopra, MacPorts potrebbe esserti più utile._

Dovresti anche installare [LilyPond](https://lilypond.org/), il programma di tipografia musicale usato da Frescobaldi per compilare la musica che inserisci.
Puoi installarlo con il gestore di pacchetti che hai scelto, oppure scaricando l’applicazione direttamente dal sito web.


# MacPorts

Per installare Frescobaldi, apri il Terminale e inserisci `sudo port install frescobaldi`.

Dopo l’installazione, per avviare Frescobaldi apri l’applicazione installata in `/Applicazioni/MacPorts` o inserisci `frescobaldi` nel Terminale.

Per configurare la riproduzione MIDI, vedi [Riproduzione MIDI in Mac OS X](Riproduzione-MIDI-in-Mac-OS-X).

Per aggiornare o disinstallare Frescobaldi, segui le istruzioni di MacPorts:
[aggiornare](https://trac.macports.org/wiki/UsingMacPortsQuickStart#Upgradingexistingports),
[disinstallare Frescobaldi](https://guide.macports.org/#using.port.uninstall)
(vedi anche [Finding Leaves](https://guide.macports.org/#using.common-tasks.findleaves)),
[disinstallare MacPorts](https://guide.macports.org/#installing.macports.uninstalling).

In MacPorts esiste anche `frescobaldi-devel`, che qualche volta potrebbe essere più aggiornato rispetto all’ultima versione rilasciata.


# Homebrew

A partire dalla versione 2.20.0, Frescobaldi è disponibile in Homebrew in forma di cask.
Ciò significa che viene distribuita la stessa applicazione precompilata disponibile nella pagina [Releases](https://github.com/wbsoft/frescobaldi/releases).

_Per questo motivo, le installazioni di Homebrew sono affette dallo stesso problema presente nelle nostre applicazioni precompilate e citato nell’avvertenza iniziale.
Se usi Homebrew, potresti [scrivere una formula](https://docs.brew.sh/Adding-Software-to-Homebrew) per Frescobaldi 3, il che risolverebbe questo problema; potrebbe esserti utile basare il tuo lavoro sulla [the formula per Frescobaldi 2](https://github.com/marnen/homebrew-extras/blob/master/frescobaldi.rb) scritta da [Marnen Laibow-Koser](https://github.com/marnen), che ha fornito Frescobaldi in Homebrew fino alla versione 2.19.0._

Per installare Frescobaldi, apri il Terminale e inserisci `brew cask install frescobaldi`.

Dopo l’installazione, troverai l’applicazione in `/Applicazioni`.

Per configurare la riproduzione MIDI, vedi [Riproduzione MIDI in Mac OS X](Riproduzione-MIDI-in-Mac-OS-X).

Per aggiornare o disinstallare Frescobaldi, segui le istruzioni di Homebrew:
[aggiorna](https://docs.brew.sh/FAQ#how-do-i-update-my-local-packages),
[disinstalla Frescobaldi](https://docs.brew.sh/FAQ#how-do-i-uninstall-a-formula),
[disinstalla Homebrew](https://docs.brew.sh/FAQ#how-do-i-uninstall-a-formula).


# Risoluzione dei problemi

Se hai qualche problema nell’installazione di Frescobaldi in Mac OS X, puoi aprire una _issue__ [qui su GitHub](https://github.com/wbsoft/frescobaldi/issues/new) oppure puoi scrivere alla [mailing list di Frescobaldi](https://groups.google.com/forum/#!forum/frescobaldi).

Dovresti anche leggere la documentazione per il tuo gestore di pacchetti, in particolare la [pagina di risoluzione dei problemi di Homebrew](https://docs.brew.sh/Troubleshooting) o [le FAQ di MacPorts](https://trac.macports.org/wiki/FAQ).


## Problemi noti

### MacPorts: <nomeutente> is not in the sudoers file

Se cerchi di usare il comando `sudo` utilizzando un utente non amministratore, riceverai il messaggio
```
<nomeutente> is not in the sudoers file.  This incident will be reported.
```

Per risolvere il problema puoi accedere a Mac OS X usando un utente amministratore, oppure puoi accedere a un account di amministratore direttamente nel Terminale, inserendo:
```
su <nomeutente-amministratore>
```

e inserendo la password dell’utente amministratore.
Ora quando usi il comando `sudo` devi inserire di nuovo la password dell’utente amministratore.
