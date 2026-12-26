# atondo-bluetti

[English](README.md) · **Italiano**

Le tue power station **Bluetti** sul computer di casa, **via Bluetooth, senza il cloud Bluetti**.
Quando i server Bluetti si bloccano, qui vedi lo stesso la carica, il solare e le uscite, e
accendi o spegni AC e DC. Anche dal telefono, se è collegato al Wi-Fi di casa.

È un programma gratuito, nato come costola di [atondo](https://atondo.app), e fatto la sera
dopo cena per dare una mano: non è un prodotto ufficiale e non ha a che fare con Bluetti.
Nessun dato esce dal tuo computer. È **senza garanzia**: lo usi a tuo rischio.

## Cosa serve

- Un PC con **Windows 10 o 11** e il **Bluetooth** (quasi tutti i portatili e i mini PC ce
  l'hanno; altrimenti va bene una chiavetta Bluetooth USB).
- Il PC **vicino alla power station**: qualche metro, come per l'app sul telefono.
- **L'app Bluetti chiusa** sul telefono: la power station accetta un solo collegamento
  Bluetooth alla volta.

## Come si usa

1. Nella colonna a destra, in **Releases**, apri l'ultima versione e scarica
   **atondo-bluetti.exe**.
2. Aprilo con un doppio clic.
   - Windows mostra **"Windows ha protetto il PC"**: il programma non ha una firma digitale
     a pagamento. Premi **Ulteriori informazioni** e poi **Esegui comunque**.
   - Windows chiede se consentire l'accesso alla rete: scegli **Reti private** e consenti,
     se vuoi vederlo anche dal telefono.
3. Si apre il browser con la pagina, e vicino all'orologio compare l'icona di atondo (verde se
   tutto risponde, arancione se qualcosa no). Accendi **Associa nuovi dispositivi Bluetooth**:
   le Bluetti vicine compaiono con un interruttore; accendilo su quelle che sono tue.

**Dal telefono**: con il telefono sul Wi-Fi di casa apri l'indirizzo scritto in fondo alla
pagina, per esempio `http://NOME-DEL-PC:8765`.

**Icona vicino all'orologio**: clic per aprire la pagina; tasto destro per **Avvia con
Windows** (parte da solo all'accesso, senza aprire la pagina), **Apri registro** ed **Esci**
(per fermarlo).

**Per vederla fuori casa** senza aprire porte sul router: installa
[Tailscale](https://tailscale.com/download) (gratuito) sul PC e sul telefono ed entra con lo
stesso account. Poi, da qualunque posto, apri sul telefono `http://NOME-DEL-PC:8765` con
Tailscale attivo. Il programma resta chiuso a internet: ci arrivano solo i tuoi dispositivi.

**Per aggiornarlo** scarica la versione nuova e sostituisci il file.

## Modelli

Quelli riconosciuti dalla libreria [bluetti-bt-lib](https://github.com/Patrick762/bluetti-bt-lib)
(AC2A, AC50B, AC60, AC70, AC180, AC200, AC300, AC500, EB3A, EL10, Elite 30 e 100 V2, EP500,
EP600, EP760, EP800, PR30 e PR100 V2…), la AP300 e la presa S1.

Sulla scheda, **tutti i valori** apre l'elenco completo di quello che la power station
comunica via Bluetooth (con i nomi originali), per chi cerca un dato in più.

Se nessuna Bluetti compare, guarda in alto a destra: **"Bluetooth: N dispositivi nell'aria"**.
Se è zero, il Bluetooth del computer non funziona (o è spento); se sono tanti ma la Bluetti non
c'è, è spenta, lontana o collegata a un altro (l'app sul telefono, o un altro programma).

Se il tuo modello compare come **"non ancora riconosciuto"**, o i valori non tornano, premi
**Copia dati per lo sviluppatore** (o **copia dati** sulla scheda) e incolla il testo nel
messaggio: serve per aggiungerlo.

## Licenze

atondo-bluetti è gratuito. Dentro l'exe ci sono queste librerie, ognuna con la sua licenza:
[bluetti-bt-lib](https://github.com/Patrick762/bluetti-bt-lib) (MIT, © Patrick762),
[bleak](https://github.com/hbldh/bleak) (MIT),
[bleak-retry-connector](https://github.com/Bluetooth-Devices/bleak-retry-connector) (MIT),
[cryptography](https://github.com/pyca/cryptography) (Apache 2.0 / BSD),
[pyasn1](https://github.com/pyasn1/pyasn1) (BSD), [crcmod](https://pypi.org/project/crcmod/) (MIT),
[simpleeval](https://github.com/danthedeckie/simpleeval) (MIT), Python (PSF) e
[PyInstaller](https://pyinstaller.org) (GPL con eccezione per i programmi costruiti).
