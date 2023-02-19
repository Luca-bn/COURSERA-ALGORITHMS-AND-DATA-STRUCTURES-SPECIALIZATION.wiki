<h1>Time Complexity</h1>

Per time complexity si intende la misurazione dell'efficienza di un algoritmo in funzione della dimensione dell'input e rappresenta il tempo richiesto per eseguirlo.<br/>
L'obiettivo dell'analisi della time complexity è di identificare algoritmi efficienti e ottimizzare le prestazioni.

<h2>Analisi della time complexity</h2>
L'analisi della time complexity coinvolge l'identificazione del numero di operazioni eseguite dall'algoritmo per una determinata dimensione dell'input. Questo numero di operazioni viene poi confrontato con la dimensione dell'input stessa per determinare la complessità temporale dell'algoritmo.
<br/><br/>
Per esempio, se abbiamo un algoritmo che ordina un array di n elementi utilizzando l'algoritmo di selection sort, dobbiamo identificare il numero di operazioni (assegnazioni e confronti) che l'algoritmo effettua. Una volta identificate queste operazioni, possiamo esprimere la time complexity dell'algoritmo come una funzione della dimensione dell'input, ovvero O(n^2) per il selection sort.

<h2>Notazioni comuni per la time complexity</h2>

La notazione <b>big O</b> è uno strumento comune utilizzato per l'analisi della time complexity. Essa fornisce un limite superiore sulla complessità temporale dell'algoritmo. Ad esempio, se un algoritmo ha una time complexity di O(n), il tempo di esecuzione cresce linearmente rispetto alla dimensione dell'input.</br>

La notazione <b>big omega(Ω)</b> fornisce un limite inferiore sulla complessità temporale dell'algoritmo. Essa indica che l'algoritmo richiederà <b>almeno</b> una certa quantità di tempo per eseguire. La notazione <b>big theta(Θ)</b> fornisce una stima <b>precisa</b> della complessità temporale dell'algoritmo, indicando che l'algoritmo richiederà un tempo simile per eseguire per tutti gli input di dimensione simile.

<h2>Relazioni tra le diverse notazioni di time complexity</h2>

Ci sono diverse relazioni tra le diverse notazioni di time complexity. Ad esempio, se un algoritmo ha una time complexity di O(n), allora la sua time complexity di big omega è anche O(n), poiché l'algoritmo richiederà almeno il tempo lineare per eseguire. Inoltre, la time complexity di big theta dell'algoritmo sarà anche O(n), poiché O(n) rappresenta sia un limite superiore che un limite inferiore sulla complessità temporale dell'algoritmo.

<h2>Tipologie di time complexity</h2>
<ul>
<li>
   <b>Costante [O(1), Ω(1), Θ(1)]:</b> questa tipologia significa che il numero di operazioni da svolgere è costante a prescindere dalle dimensioni dell'input.
</li>
<li>
   <b>Logaritmica [O(logn), Ω(logn), Θ(logn)]:</b> in questo caso le operazioni da svolgere aumentano in modo logaritmico al crescere della dimensione dell'input.
</li>
<li>
   <b>Lineare [O(n), Ω(n), Θ(n)]:</b> in questo caso le operazioni da svolgere aumentano in modo lineare al crescere della dimensione dell'input.
</li>
<li>
   <b>Polinomiale [O(n^2), Ω(n^2), Θ(n^2)]:</b> in questo caso le operazioni da svolgere aumentano in modo polinomiale al crescere della dimensione dell'input.
</li>
<li>
   <b>Esponenziale [O(2^n), Ω(2^n), Θ(2^n)]:</b> in questo caso le operazioni da svolgere aumentano in modo esponenziale al crescere della dimensione dell'input.
</li>
<li>
   <b>Fattoriale [O(n!), Ω(n!), Θ(n!)]:</b> in questo caso le operazioni da svolgere aumentano in modo fattoriale al crescere della dimensione dell'input.
</li>
</ul>

Queste sono le relazioni tra le diverse tipologie:<br/>
<b>O(1) << O(logn) << O(n) << O(n^2) << O(2^n) << O(n!)</b><br/>
In fase di scrittura delle notazioni, vengono omesse le costanti ed in caso di più tipologie differenti, viene presa quella "maggiore".<br/> Ad esempio, O(3n + 7n^2 + 2^n) può essere espressa come O(2^n)

<h1>Space complexity</h1>
La Space Complexity di un algoritmo si riferisce alla quantità di memoria che viene utilizzata dall'algoritmo per risolvere un problema. In altre parole, la Space Complexity ci dice quanto spazio di memoria è richiesto dall'algoritmo per eseguire la sua attività. Anche la Space Complexity è espressa con la notazione "O", così come la Time Complexity.<br/><br/>
Per calcolare la Space Complexity di un algoritmo, dobbiamo prendere in considerazione lo spazio richiesto per variabili, matrici, strutture dati, funzioni richiamate, e qualsiasi altro spazio di memoria che viene utilizzato durante l'esecuzione dell'algoritmo.<br/><br/>
Per quanto riguarda le notazioni utilizzate, vale lo stesso discorso della time complexity.<br/><br/>
Nella valutazione della space complexity di un algoritmo è importante considerare non solo la quantità di memoria richiesta per archiviare i dati di input, ma anche la memoria ausiliaria utilizzata durante l'esecuzione dell'algoritmo.
<br/><br/>
La memoria ausiliaria si riferisce alla quantità di memoria aggiuntiva richiesta dall'algoritmo per elaborare i dati di input. Ciò può includere l'allocazione di nuovi oggetti, strutture dati temporanee o l'utilizzo di una pila o di una coda.
<br/><br/>
Ad esempio, consideriamo l'algoritmo di ordinamento quicksort. Questo algoritmo utilizza un'area di memoria ausiliaria per eseguire la sua implementazione ricorsiva. In particolare, l'algoritmo utilizza uno stack per mantenere traccia delle chiamate ricorsive e delle relative partizioni di array.
<br/><br/>
La quantità di memoria ausiliaria utilizzata da un algoritmo può avere un impatto significativo sulla sua efficienza e sulla sua space complexity. In particolare, se un algoritmo utilizza una grande quantità di memoria ausiliaria, potrebbe non essere efficiente per l'elaborazione di grandi quantità di dati.
