# atondo-bluetti

Le tue power station **Bluetti** sul computer di casa, **via Bluetooth, senza il cloud Bluetti**.
Quando i server Bluetti si bloccano, qui vedi lo stesso la carica, il solare e le uscite, e
accendi o spegni AC e DC. Anche dal telefono, se è collegato al Wi-Fi di casa.

È un programma gratuito, nato come costola di [atondo](https://atondo.app), e fatto la sera
dopo cena per dare una mano: non è un prodotto ufficiale e non ha a che fare con Bluetti.
Nessun dato esce dal tuo computer.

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
3. Si apre una finestra nera con gli indirizzi, e il browser con la pagina delle tue Bluetti.
   Dopo qualche secondo compaiono le power station vicine.

**Dal telefono**: con il telefono sul Wi-Fi di casa apri l'indirizzo scritto in fondo alla
pagina, per esempio `http://NOME-DEL-PC:8765`.

**Per fermarlo** chiudi la finestra nera. Per farlo partire con il computer, metti un
collegamento all'exe nella cartella Esecuzione automatica (Win+R, scrivi `shell:startup`).

**Per aggiornarlo** scarica la versione nuova e sostituisci il file.

## Modelli

Quelli riconosciuti dalla libreria [bluetti-bt-lib](https://github.com/Patrick762/bluetti-bt-lib)
(AC2A, AC50B, AC60, AC70, AC180, AC200, AC300, AC500, EB3A, EL10, Elite 30 e 100 V2, EP500,
EP600, EP760, EP800, PR30 e PR100 V2…), la AP300 e la presa S1.

Se il tuo modello compare come **"non ancora riconosciuto"**, o i valori non tornano, premi
**Copia dati per lo sviluppatore** (o **copia dati** sulla scheda) e incolla il testo nel
messaggio: serve per aggiungerlo.
