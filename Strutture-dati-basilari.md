<h1>Arrays e LinkedLists</h1>
<h2>Arrays</h2>
<b>Definizione</b>: Un array è una struttura dati che rappresenta una sequenza di elementi dello stesso tipo. Gli elementi dell'array sono memorizzati in posizioni di memoria adiacenti, e sono accessibili tramite un indice.
<br/><br/>
<b>Vantaggi degli array</b>: Gli array offrono diversi vantaggi rispetto ad altre strutture dati:
<ul>
<li>
<b>Accesso diretto agli elementi</b>: Gli elementi di un array sono memorizzati in posizioni di memoria adiacenti, il che significa che gli elementi possono essere acceduti direttamente tramite un indice. Ciò consente di accedere agli elementi in modo molto efficiente, senza dover attraversare l'intera struttura dati.
</li><li>
<b>Velocità</b>: Gli array sono tra le strutture dati più veloci, in quanto gli elementi possono essere acceduti direttamente tramite un indice, senza dover attraversare la struttura dati. Questo rende gli array particolarmente utili quando si deve accedere a grandi quantità di dati in modo rapido.
</li><li>
<b>Facilità di utilizzo</b>: Gli array sono molto facili da utilizzare, in quanto l'accesso agli elementi è semplice e diretto. Inoltre, molte lingue di programmazione offrono una sintassi semplice e intuitiva per la dichiarazione e l'inizializzazione degli array.
</li>
</ul>
<b>Time complexity nelle principali operazioni:</b>
<table><thead><tr><th>Operazione</th><th>Descrizione</th><th>Time Complexity</th></tr></thead><tbody><tr><td>Accesso</td><td>Accesso ad un elemento specifico tramite l'indice</td><td>O(1)</td></tr><tr><td>Inserimento in coda</td><td>Inserimento di un elemento in coda all'array</td><td>O(1)</td></tr><tr><td>Inserimento in testa</td><td>Inserimento di un elemento in testa all'array</td><td>O(n)</td></tr><tr><td>Inserimento in posizione arbitraria</td><td>Inserimento di un elemento in una posizione arbitraria dell'array</td><td>O(n)</td></tr><tr><td>Rimozione in coda</td><td>Rimozione dell'ultimo elemento dell'array</td><td>O(1)</td></tr><tr><td>Rimozione in testa</td><td>Rimozione del primo elemento dell'array</td><td>O(n)</td></tr><tr><td>Rimozione in posizione arbitraria</td><td>Rimozione di un elemento in una posizione arbitraria dell'array</td><td>O(n)</td></tr><tr><td>Ricerca lineare</td><td>Ricerca di un elemento all'interno dell'array tramite un ciclo for</td><td>O(n)</td></tr><tr><td>Ricerca binaria</td><td>Ricerca di un elemento all'interno di un array ordinato</td><td>O(log n)</td></tr><tr><td>Ordinamento</td><td>Ordinamento di un array con l'algoritmo QuickSort o MergeSort</td><td>O(n log n)</td></tr><tr><td>Concatenazione</td><td>Unione di due array in uno unico</td><td>O(n)</td></tr><tr><td>Copia</td><td>Creazione di una copia di un array</td><td>O(n)</td></tr></tbody></table>
In generale, gli array sono molto efficienti per l'accesso agli elementi, ma meno efficienti per l'inserimento e la cancellazione di elementi. 
<br/><br/>
<b>Array multidimensionali:</b><br/>
Gli array multidimensionali sono una variante degli array in cui i dati sono organizzati in modo bidimensionale o tridimensionale, o in generale, in un numero maggiore di dimensioni. In pratica, un array multidimensionale è un array di array, in cui ogni elemento dell'array esterno contiene un array interno. Ogni array interno rappresenta una dimensione aggiuntiva dell'array complessivo.
<br/><br/>
Per esempio, un array bidimensionale può essere utilizzato per rappresentare una matrice, in cui i dati sono organizzati in righe e colonne. Un array tridimensionale può essere utilizzato per rappresentare una struttura a tre dimensioni, come ad esempio un cubo. In generale, un array n-dimensionale può essere utilizzato per rappresentare una struttura dati complessa che richiede una organizzazione multidimensionale dei dati.
<br/><br/>
Per accedere agli elementi di un array multidimensionale, è necessario specificare l'indice per ogni dimensione. Ad esempio, se si vuole accedere all'elemento nella riga i e nella colonna j di una matrice bidimensionale, si utilizzano gli indici [i][j]. Nel caso di un array tridimensionale, si utilizzano gli indici [i][j][k] per accedere all'elemento nella posizione (i, j, k).

<h2>LinkedLists</h2>
Le linked list sono una struttura dati che permette di memorizzare e organizzare una sequenza di elementi. A differenza degli array, le linked list non allocano un blocco continuo di memoria per contenere gli elementi, ma invece ogni elemento viene allocato separatamente e collegato ad altri elementi tramite un puntatore.

In una linked list, ogni elemento (noto come nodo) contiene un valore e un puntatore (o riferimento) all'elemento successivo nella sequenza. L'ultimo elemento della sequenza ha un puntatore nullo che indica la fine della lista. Una linked list può essere vista come una serie di nodi collegati in modo da formare una catena.

Le linked list sono utili per implementare molte strutture dati come le code e le pile. Ad esempio, in una coda, i nuovi elementi vengono inseriti alla fine della lista, mentre gli elementi vengono rimossi dalla testa della lista. In una pila, gli elementi vengono aggiunti e rimossi dalla testa della lista.

Un vantaggio delle linked list rispetto agli array è che le operazioni di inserimento e rimozione degli elementi sono efficienti. In un array, l'inserimento o la rimozione di un elemento richiede di spostare tutti gli elementi successivi nell'array per fare spazio. In una linked list, invece, l'inserimento o la rimozione di un elemento richiede solo di aggiornare i puntatori tra i nodi adiacenti.

Tuttavia, le linked list possono essere meno efficienti degli array per l'accesso casuale agli elementi, in quanto non consentono di accedere direttamente a un elemento in una posizione specifica, ma richiedono di scorrere l'intera lista partendo dall'inizio o dalla fine.

<b>Principali operazioni supportate e time complexity</b>
<table>
  <thead>
    <tr>
      <th>Operazione</th>
      <th>Descrizione</th>
      <th>Complessità Temporale</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Accesso (get)</td>
      <td>Recupera l'elemento in una posizione specifica</td>
      <td>O(n) nel caso peggiore, dove n è la lunghezza della lista</td>
    </tr>
    <tr>
      <td>Inserimento in testa (prepend)</td>
      <td>Inserisce un elemento all'inizio della lista</td>
      <td>O(1)</td>
    </tr>
    <tr>
      <td>Inserimento in coda (append)</td>
      <td>Inserisce un elemento alla fine della lista</td>
      <td>O(1)</td>
    </tr>
    <tr>
      <td>Inserimento in posizione specifica (insert)</td>
      <td>Inserisce un elemento in una posizione specifica</td>
      <td>O(n) nel caso peggiore, dove n è la lunghezza della lista</td>
    </tr>
    <tr>
      <td>Rimozione in testa (pop)</td>
      <td>Rimuove il primo elemento della lista</td>
      <td>O(1)</td>
    </tr>
    <tr>
      <td>Rimozione in coda (removeLast)</td>
      <td>Rimuove l'ultimo elemento della lista</td>
      <td>O(1)</td>
    </tr>
    <tr>
      <td>Rimozione in posizione specifica (removeAt)</td>
      <td>Rimuove un elemento in una posizione specifica</td>
      <td>O(n) nel caso peggiore, dove n è la lunghezza della lista</td>
    </tr>
    <tr>
      <td>Ricerca (search)</td>
      <td>Cerca un elemento nella lista</td>
      <td>O(n) nel caso peggiore, dove n è la lunghezza della lista</td>
    </tr>
    <tr>
      <td>Scorrimento in avanti (forward traversal)</td>
      <td>Visita tutti gli elementi della lista in avanti</td>
      <td>O(n), dove n è la lunghezza della lista</td>
    </tr>
    <tr>
      <td>Scorrimento all'indietro (backward traversal)</td>
      <td>Visita tutti gli elementi della lista all'indietro</td>
      <td>O(n), dove n è la lunghezza della lista</td>
    </tr>
  </tbody>
</table>

<b>NB:</b> in questa tabella sono elencate le principali operazioni con relativa time complexity riferite ad una <u><b>Doubly-Linked List con implementazione della "tail".</b></u><br/>
La differenza tra una doubly-linked list ed una singly-linked list consiste nel fatto che nella prima, gli elementi oltre ad avere un puntamento verso il nodo successivo, hanno anche un puntamento verso il nodo precedente, in questo modo la lista può essere attraversata in 2 direzioni (in avanti ed all'indietro). <br/>
La coda (tail) invece, sta a significare che la lista, oltre ad avere un puntamento al primo elemento al suo interno (head), ha un puntamento anche all'ultimo elemento (in caso di 1 solo elemento all'interno della lista, head e tail punteranno allo stesso elemento), in questo modo è possibile rimuovere l'ultimo elemento della lista in O(1).

<h1>Stacks e Queues</h1>
<h2>Stacks</h2>
Uno stack è una struttura dati che viene utilizzata per contenere una collezione di elementi in cui questi possono essere aggiunti o rimossi solo dall'estremità superiore della struttura.

Un'immagine comune utilizzata per descrivere uno stack è quella di una pila di piatti. I piatti rappresentano gli elementi e la pila rappresenta lo stack. Quando si aggiunge un nuovo piatto alla pila, viene messo in cima agli altri piatti, e quando se ne rimuove uno, viene rimosso dallo stesso punto.

Lo stack segue la regola LIFO (Last-In, First-Out), il che significa che l'ultimo elemento aggiunto allo stack sarà il primo a essere rimosso. Per questo motivo, lo stack viene anche chiamato pila.

Le operazioni principali che possono essere effettuate su uno stack includono:

<ul>
<li>push(): aggiunge un elemento in cima allo stack.</li>
<li>pop(): rimuove l'elemento in cima allo stack.</li>
<li>peek(): restituisce l'elemento in cima allo stack senza rimuoverlo.</li>
<li>isEmpty(): verifica se lo stack è vuoto o meno.</li>
</ul>

Gli stack possono essere implementati utilizzando una LinkedList, dove ogni inserimento viene fatto in testa (o in coda) alla lista, e la rimozione viene sempre fatta dallo stesso punto in cui gli elementi vengono inseriti.
In questo modo, tutte le operazioni elencate vengono eseguite in O(1).

<h2>Queues</h2>
Una coda (o "queue" in inglese) è una struttura dati che viene utilizzata per contenere una collezione di elementi in cui gli elementi possono essere aggiunti solo alla fine della coda e rimossi solo dall'inizio della coda.

Un'immagine comune utilizzata per descrivere una coda è quella di una fila di persone in attesa alla cassa di un negozio. Ogni persona rappresenta un elemento della coda e quando una nuova persona si unisce alla fila, si unisce alla fine, mentre quando una persona viene servita e lascia la fila, viene rimossa dall'inizio.

La coda segue la regola FIFO (First-In, First-Out), il che significa che il primo elemento ad essere aggiunto alla coda è anche il primo a essere rimosso.

Le operazioni principali che possono essere effettuate su una coda includono:

<ul>
<li>enqueue(): aggiunge un elemento alla fine della coda.</li>
<li>dequeue(): rimuove l'elemento all'inizio della coda.</li>
<li>front(): restituisce l'elemento all'inizio della coda senza rimuoverlo.</li>
<li>isEmpty(): verifica se la coda è vuota o meno.</li>
</ul>

Anche le queue possono essere implementate utilizzando una LinkedList, dove ogni inserimento viene fatto in testa (o in coda) alla lista, e la rimozione viene sempre fatta dal punto opposto in cui gli elementi vengono inseriti (esempio, se gli elemento vengono tutti inseriti in coda, la rimozione li rimoverà dalla testa e viceversa).
In questo modo, tutte le operazioni elencate vengono eseguite in O(1).

<h1>Trees</h1>
un albero (o "tree" in inglese) è una struttura dati gerarchica composta da nodi collegati da archi. Ogni nodo nell'albero può avere uno o più figli (ad eccezione della radice dell'albero, che non ha alcun padre) e ogni nodo può avere solo un padre.

Un'immagine comune utilizzata per descrivere un albero è quella di un albero genealogico, in cui la radice dell'albero rappresenta l'antenato comune e i nodi successivi rappresentano i discendenti.

Ogni nodo dell'albero può contenere una serie di dati, come un valore numerico, una stringa di testo o un puntatore ad altre strutture dati. L'albero viene solitamente rappresentato graficamente con la radice in cima e i nodi figli disposti in basso.

Ci sono molti tipi di alberi, ognuno dei quali ha le sue proprietà e regole. Ad esempio:
<ul>
<li>Un albero binario è un tipo di albero in cui ogni nodo può avere al massimo due figli, uno a sinistra e uno a destra.</li>
<li>Un albero di ricerca binario è un albero binario in cui ogni nodo ha un valore maggiore di tutti i nodi a sinistra e un valore minore di tutti i nodi a destra.</li>
<li>Un albero AVL è un tipo di albero di ricerca binario in cui ogni sottoalbero ha una differenza massima di altezza di 1.</li>
<li>Un albero n-ario è un tipo di albero in cui ogni nodo può avere fino a n figli.</li>
</ul>

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/5f/Tree_%28computer_science%29.svg/800px-Tree_%28computer_science%29.svg.png" height="250px"/>
