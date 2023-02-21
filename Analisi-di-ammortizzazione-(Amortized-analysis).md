<h1>Analisi di ammortizzazione (Amortized analysis)</h1>
'analisi di ammortizzazione (amortized analysis) è una tecnica di analisi degli algoritmi che cerca di determinare il costo totale di una serie di operazioni su un determinato algoritmo, piuttosto che il costo di una singola operazione. In altre parole, l'analisi di ammortizzazione valuta il costo medio delle operazioni eseguite su un algoritmo nel tempo.
<br/><br/>
L'analisi di ammortizzazione può essere utile in situazioni in cui un'operazione è costosa, ma viene eseguita solo raramente, mentre altre operazioni meno costose sono eseguite più frequentemente. In questo caso, il costo totale delle operazioni meno costose può superare il costo delle operazioni più costose, anche se queste ultime sono le uniche che richiedono un'analisi accurata.
<br/><br/>
L'analisi di ammortizzazione è spesso utilizzata per valutare la complessità temporale degli algoritmi in cui le operazioni hanno costi variabili. Ad esempio, l'analisi di ammortizzazione può essere utilizzata per valutare la complessità temporale degli algoritmi di hashing, in cui la maggior parte delle operazioni ha un costo costante, ma alcune operazioni hanno un costo che dipende dal numero di collisioni.

<h1>Metodi utilizzati</h1>
<h2>Aggregate method</h2>
In questo metodo, si calcola il costo totale di n operazioni su un algoritmo e si divide per n per ottenere il costo medio per operazione. Questo costo medio viene quindi utilizzato per valutare il costo di ogni operazione.
<br/><br/>
In altre parole, invece di calcolare il costo di ogni operazione singolarmente, si considera il costo totale di tutte le operazioni e lo si divide per il numero di operazioni. In questo modo, il costo medio per operazione tiene conto dei costi di tutte le operazioni, anche quelle a basso costo.

<h3>Esempio di utilizzo</h3>
Supponiamo di avere un'implementazione di una coda (queue) che utilizza un array circolare. La coda ha un puntatore alla testa (head) e un puntatore alla coda (tail) dell'array, e supporta le operazioni di inserimento (enqueue) e rimozione (dequeue) di un elemento dalla coda. Inizialmente, la coda è vuota.
<br/><br/>
L'operazione di enqueue aggiunge un elemento in fondo alla coda e l'operazione di dequeue rimuove l'elemento in testa alla coda. Se la coda si riempie, l'array viene espanso per aumentare la sua dimensione.
<br/><br/>
Supponiamo che l'espansione dell'array richieda un costo O(n) e che l'inserimento e la rimozione di un elemento siano operazioni O(1) se la coda non è piena. Inoltre, supponiamo di voler eseguire n operazioni su questa coda.
<br/><br/>
Utilizzando l'aggregate method, possiamo calcolare il costo totale di n operazioni di enqueue e dequeue e dividerlo per n per ottenere il costo medio per operazione.
<br/><br/>
Se la coda non si espande, il costo totale delle n operazioni sarebbe di O(n), e il costo medio per operazione sarebbe di O(1). Se la coda si espande, il costo totale delle n operazioni sarebbe di O(n + k), dove k è il numero di volte in cui la coda si espande. Dividendo per n, il costo medio per operazione sarebbe di O((n + k)/n) = O(n/n + k/n) = O(1 + k/n).
<br/><br/>
Quindi, utilizzando l'aggregate method, possiamo dire che il costo medio per operazione della coda è O(1 + k/n). Ciò significa che il costo di ogni operazione di enqueue e dequeue è O(1 + k/n), tenendo conto del fatto che l'espansione dell'array potrebbe accadere solo raramente. In questo modo, possiamo valutare il costo di ogni operazione sulla coda in modo accurato e ragionevole.

<h2>Banker's method</h2>
il Banker's method, o metodo del banchiere, è un metodo utilizzato nell'analisi di ammortizzazione che mira a prevenire le situazioni in cui un'operazione può richiedere più risorse di quelle disponibili.
<br/><br/>
Il metodo del banchiere è spesso utilizzato in contesti in cui le risorse disponibili sono limitate e vengono assegnate dinamicamente alle operazioni in base alle loro esigenze. Ad esempio, il metodo può essere utilizzato nell'allocazione delle risorse di un sistema operativo, come la memoria o le CPU.
<br/><br/>
Il Banker's method si basa sull'idea di assegnare un certo numero di crediti a ciascuna operazione, in modo che le operazioni che richiedono più risorse ricevano più crediti. Ogni volta che un'operazione utilizza una risorsa, il numero di crediti di quella operazione viene ridotto di un valore corrispondente al costo della risorsa utilizzata. Se il numero di crediti di un'operazione raggiunge lo zero, l'operazione non può più utilizzare risorse aggiuntive e deve attendere finché non viene assegnato un nuovo blocco di crediti.
<br/><br/>
Il Banker's method garantisce che le risorse vengano utilizzate in modo efficiente e che le operazioni siano in grado di completare il loro lavoro senza interruzioni o deadlock. Inoltre, il metodo garantisce che le risorse vengano utilizzate in modo equo tra le varie operazioni.
<br/><br/>
L'analisi di ammortizzazione con il metodo del banchiere prevede di calcolare il numero di crediti necessari per ogni operazione, in modo che tutte le operazioni possano completare il loro lavoro senza bloccarsi. Ciò richiede una conoscenza dettagliata delle risorse richieste da ciascuna operazione e del loro costo.

<h3>Esempio di utilizzo</h3>
Supponiamo di avere un algoritmo che deve elaborare una sequenza di N elementi. Ogni volta che viene elaborato un elemento, il costo dell'operazione è di 1 unità di tempo. Tuttavia, per ogni k elementi elaborati, l'algoritmo deve svolgere una costosa operazione di elaborazione dei dati che richiede k unità di tempo. Supponiamo che il nostro obiettivo sia quello di determinare il tempo totale necessario per elaborare l'intera sequenza di N elementi.
<br/><br/>
Per utilizzare il metodo del banchiere in questo caso, iniziamo assegnando una "banca" di tempo (time bank) di N unità di tempo all'algoritmo, corrispondente al tempo totale necessario per elaborare tutti gli N elementi. Ad ogni iterazione dell'algoritmo, sottraiamo 1 unità di tempo dal saldo della banca. In questo modo, possiamo garantire che il tempo di elaborazione complessivo non superi mai N unità di tempo.
<br/><br/>
Ora, ogni volta che vengono elaborati k elementi, l'algoritmo richiede k unità di tempo aggiuntive per l'operazione costosa di elaborazione dei dati. Tuttavia, poiché abbiamo a disposizione un massimo di N unità di tempo per elaborare l'intera sequenza, possiamo "prestare" fino a k unità di tempo dalla banca per coprire questo costo aggiuntivo. In questo modo, il tempo di elaborazione complessivo per l'intera sequenza di N elementi sarà sempre inferiore o uguale a 2N unità di tempo.
<br/><br/>
In pratica, il metodo del banchiere ci consente di stabilizzare l'uso del tempo dell'algoritmo su una serie di operazioni, in modo da evitare picchi di utilizzo della CPU che potrebbero causare problemi come il rallentamento dell'esecuzione del programma. Tuttavia, va tenuto presente che questo esempio è molto semplificato e che l'applicazione del metodo del banchiere può essere molto più complessa in situazioni reali con algoritmi più complessi.

<h2>Physicist’s Method</h2>
Il Physicist's Method è un altro metodo di analisi di ammortizzazione utilizzato per calcolare la complessità temporale media di un algoritmo. Questo metodo si basa sulla costruzione di una funzione di potenziale che rappresenta la quantità di "energia" disponibile in un sistema.
<br/><br/>
Nell'ambito dell'analisi di ammortizzazione, il Physicist's Method prevede la definizione di una funzione di potenziale Φ che descrive l'energia accumulata durante l'esecuzione dell'algoritmo. Inizialmente, la funzione di potenziale viene impostata su un valore iniziale Φ_0, corrispondente all'energia disponibile all'inizio dell'esecuzione dell'algoritmo.
<br/><br/>
Durante l'esecuzione dell'algoritmo, la funzione di potenziale viene aggiornata ad ogni operazione eseguita. L'aggiornamento della funzione di potenziale dipende dal costo dell'operazione corrente e dalla variazione di energia associata ad essa. In particolare, il costo dell'operazione corrente viene sottratto dalla funzione di potenziale, mentre la variazione di energia viene aggiunta.
<br/><br/>
L'idea di base del Physicist's Method è che la complessità temporale media dell'algoritmo può essere calcolata come la somma dei costi delle singole operazioni, pesata dalla variazione di energia associata a ciascuna operazione. In altre parole, la complessità temporale media può essere vista come la somma del costo delle operazioni e del contributo della variazione di energia.
<br/><br/>
In termini matematici, la complessità temporale media T(n) dell'algoritmo per un input di dimensione n può essere calcolata come:<br/>
T(n) = Σi=1..n ci + Φ(n) - Φ(0)
<br/><br/>
dove ci rappresenta il costo dell'i-esima operazione, Φ(n) è il valore della funzione di potenziale all'operazione n e Φ(0) è il valore iniziale della funzione di potenziale.
<br/><br/>
L'uso del Physicist's Method nell'analisi di ammortizzazione può essere utile per calcolare la complessità temporale media di algoritmi che coinvolgono operazioni di costo variabile e che possono avere effetti cumulativi sulla complessità complessiva dell'algoritmo. Tuttavia, va notato che la definizione della funzione di potenziale e l'aggiornamento durante l'esecuzione dell'algoritmo possono essere complessi e richiedono una certa esperienza e conoscenza della struttura dell'algoritmo.

<h3>Esempio di utilizzo</h3>
Supponiamo di avere un'implementazione di una pila che supporta tre operazioni: push (aggiunta di un elemento in cima alla pila), pop (rimozione dell'elemento in cima alla pila) e top (lettura dell'elemento in cima alla pila). Inoltre, supponiamo che la pop operazione, se eseguita su una pila vuota, richieda di effettuare un'operazione costosa per ripristinare la pila.
<br/><br/>
Possiamo utilizzare il Physicist's Method per analizzare l'ammortizzazione del costo delle operazioni su questa pila. Definiamo la funzione di potenziale Φ come il doppio della dimensione della pila (ovvero Φ(S) = 2 * |S|, dove |S| è la dimensione della pila S).
<br/><br/>
Inizialmente, la funzione di potenziale Φ_0 è pari a zero perché la pila è vuota. Supponiamo ora di eseguire n operazioni sulla pila, tra cui k operazioni di pop su una pila vuota.
<br/><br/>
Il costo di ogni push e top è costante e pari a 1. Il costo di ogni pop è pari a 1 se la pila non è vuota, ma è pari a m (dove m è la dimensione della pila) se la pila è vuota.
<br/><br/>
L'aggiornamento della funzione di potenziale durante l'esecuzione delle operazioni è il seguente:
<br/><br/>
per ogni operazione di push, la funzione di potenziale aumenta di 2 (perché la dimensione della pila aumenta di 1 e quindi Φ(S) aumenta di 2).
per ogni operazione di top, la funzione di potenziale rimane invariata (perché la dimensione della pila non cambia).
per ogni operazione di pop, se la pila non è vuota, la funzione di potenziale diminuisce di 2 (perché la dimensione della pila diminuisce di 1 e quindi Φ(S) diminuisce di 2), mentre se la pila è vuota, la funzione di potenziale diminuisce di m e aumenta di 2 (perché la dimensione della pila diventa 0 e quindi Φ(S) diminuisce di m, ma poi aumenta di 2 perché abbiamo effettuato un'operazione costosa per ripristinare la pila).
A questo punto, possiamo calcolare la complessità temporale media T(n) dell'algoritmo utilizzando la formula del Physicist's Method:
<br/><br/>
T(n) = Σi=1..n ci + Φ(n) - Φ(0)<br/>
= (n - k) + k(m + 2) + 2n<br/>
= nm/n + 2n<br/>
= O(n)
<br/><br/>
In questo caso, abbiamo dimostrato che il costo medio di qualsiasi sequenza di n operazioni su questa pila è O(n), indipendentemente dal numero di operazioni di pop effettuate su una pila vuota.