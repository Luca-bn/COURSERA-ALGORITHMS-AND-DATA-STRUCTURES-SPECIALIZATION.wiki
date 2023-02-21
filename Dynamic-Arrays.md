<h1>Array dinamici</h1>
Un array dinamico è un'implementazione di un array in cui la dimensione può essere modificata durante l'esecuzione del programma. In altre parole, un array dinamico ti permette di aggiungere o rimuovere elementi dall'array a seconda delle esigenze del programma.
<br/><br/>
A differenza di un array statico, che ha una dimensione fissa definita durante la compilazione del programma, un array dinamico può crescere o diminuire di dimensione a seconda delle necessità dell'applicazione. Questo lo rende molto più flessibile e utile in situazioni in cui la dimensione dell'array è incerta o può variare durante l'esecuzione del programma.
<br/><br/>
Per implementare un array dinamico, solitamente si utilizza una struttura dati chiamata "vettore dinamico" o "lista concatenata". Un vettore dinamico è un'implementazione di un array dinamico che alloca una quantità di memoria sufficiente per contenere un certo numero di elementi, e poi quando il limite viene raggiunto alloca più memoria per ospitare gli elementi successivi.
<br/><br/>
In pratica, quando si vuole aggiungere un elemento in un vettore dinamico, si controlla se c'è spazio disponibile; se sì, l'elemento viene semplicemente inserito nell'array. Se invece è pieno, viene creato un nuovo array più grande di quello precedente, vengono copiati tutti gli elementi dell'array precedente in quello nuovo ed infine viene inserito il nuovo elemento.
<br/><br/>
La rimozione degli elementi da un array dinamico può avvenire in modo simile all'aggiunta: se si rimuove un elemento dall'array, la memoria viene liberata e gli elementi successivi vengono spostati indietro per riempire lo spazio vuoto.
<br/><br/>
In sintesi, gli array dinamici offrono una maggiore flessibilità rispetto agli array statici, in quanto consentono di modificare la dimensione dell'array durante l'esecuzione del programma. Tuttavia, l'utilizzo di un array dinamico richiede una maggiore attenzione alla gestione della memoria, in quanto è necessario allocare e liberare la memoria in modo esplicito.
<br/><br/>
E' da notare quindi che inserire un nuovo elemento all'interno di un array dinamico a volte può richiedere O(n) come runtime, in quanto qualora l'array fosse pieno, sarà necessario crearne uno nuovo (con capacità maggiore del precedente) e spostare gli elementi dal vecchio al nuovo array.<br/>
Tuttavia, visto che questa operazione è un qualcosa che accade molto di rado (solo quando si raggiunge la capacità massima), si può dire che l'inserimento di un elemento avviene in O(1).<br/>
Per maggiori dettagli su questa parte, si rimanda alla sezione relativa all'<a href="https://github.com/LucaBuono/COURSERA-ALGORITHMS-AND-DATA-STRUCTURES-SPECIALIZATION/wiki/Analisi-di-ammortizzazione-(Amortized-analysis)">Analisi-di-ammortizzazione-(Amortized-analysis)</a>
<br/>
<h2>Principali operazioni e runtime</h2>
<table>
  <thead>
    <tr>
      <th><b>Operazione</b></th>
      <th><b>Descrizione</b></th>
      <th><b>Tempo di Esecuzione</b></th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>Creazione</b></td>
      <td>Creare un nuovo array dinamico con una certa dimensione iniziale.</td>
      <td><b>O(1)</b></td>
    </tr>
    <tr>
      <td><b>Accesso</b></td>
      <td>Accedere ad un elemento specifico dell'array.</td>
      <td><b>O(1)</b></td>
    </tr>
    <tr>
      <td><b>Inserimento</b></td>
      <td>Inserire un elemento in una posizione specifica dell'array.</td>
      <td><b>O(n)</b></td>
    </tr>
    <tr>
      <td><b>Cancellazione</b></td>
      <td>Rimuovere un elemento da una posizione specifica dell'array.</td>
      <td><b>O(n)</b></td>
    </tr>
    <tr>
      <td><b>Ricerca</b></td>
      <td>Ricercare la posizione di un elemento all'interno dell'array.</td>
      <td><b>O(n)</b></td>
    </tr>
    <tr>
      <td><b>Estensione</b></td>
      <td>Aumentare la dimensione dell'array dinamico.</td>
      <td><b>O(n)</b></td>
    </tr>
    <tr>
      <td><b>Riduzione</b></td>
      <td>Ridurre la dimensione dell'array dinamico.</td>
      <td><b>O(n)</b></td>
    </tr>
  </tbody>
</table>

<h2>Strategie di ridimensionamento</h2>
<ul>
<li>
<b>Ridimensionamento geometrico</b>: questa strategia prevede di raddoppiare o dimezzare la capacità dell'array ogni volta che la sua capacità massima viene raggiunta o superata. Questo tipo di ridimensionamento può essere efficiente in quanto la complessità dell'operazione di ridimensionamento è O(n), dove n è il numero di elementi nell'array, e non richiede molte operazioni di ridimensionamento, ma può anche essere inefficiente se l'array si riempie rapidamente, in quanto potrebbero essere riservati troppi spazi vuoti.
</li><li>
<b>Ridimensionamento additivo</b>: questa strategia prevede di aumentare la capacità dell'array di un valore fisso ogni volta che la capacità massima viene raggiunta o superata. Ad esempio, si potrebbe aumentare la capacità dell'array di 10 elementi ogni volta che l'array raggiunge la sua capacità massima. Questo tipo di ridimensionamento può essere meno efficiente di quello geometrico, ma ha il vantaggio di evitare la creazione di troppi spazi vuoti nell'array.
</li><li>
<b>Ridimensionamento esponenziale</b>: questa strategia prevede di aumentare la capacità dell'array esponenzialmente ogni volta che la capacità massima viene raggiunta o superata. Ad esempio, si potrebbe aumentare la capacità dell'array di una quantità pari a 2^n ogni volta che l'array raggiunge la sua capacità massima. Questo tipo di ridimensionamento può essere più efficiente di quello additivo, ma può anche creare molti spazi vuoti nell'array.
</li><li>
<b>Ridimensionamento basato su percentuale</b>: questa strategia prevede di aumentare o ridurre la capacità dell'array in base a una percentuale del numero di elementi nell'array. Ad esempio, si potrebbe aumentare la capacità dell'array del 50% ogni volta che l'array raggiunge la sua capacità massima e si potrebbe ridurre la capacità dell'array del 50% ogni volta che l'array ha meno della metà dei suoi elementi. Questo tipo di ridimensionamento può essere efficiente, ma richiede un po' di calcolo in più rispetto ad altre strategie.
</li></ul>