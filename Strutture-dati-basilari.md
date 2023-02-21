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

Di seguito vengono espresse le principali terminologie utilizzate quando si parla di strutture dati ad albero, in riferimento all'immagine sulla sinistra:
<table>
    <thead>
        <tr>
            <td><b>Albero di riferimento</b></td>
            <td><b>Terminologia</b></td>
            <td><b>Esempio</b></td>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td rowspan="9"><img src="https://upload.wikimedia.org/wikipedia/commons/thumb/5/5f/Tree_%28computer_science%29.svg/800px-Tree_%28computer_science%29.svg.png"/></td>
            <td><b>Nodo</b>: un elemento dell'albero che contiene un valore e uno o più puntatori ai suoi figli (a
                seconda del tipo di albero).</td>
            <td>In questo caso tutti gli elementi dell'albero sono nodi (2, 7, 5, 10 ...)</td>
        </tr>
        <tr>
            <td><b>Radice (root)</b>: la radice è il nodo superiore dell'albero, il punto di partenza da cui inizia l'albero.
                Ogni albero ha esattamente una radice.</td>
            <td>In questo caso la root è il numero 2 (l'elemento in rosso)</td>
        </tr>
        <tr>
            <td><b>Figlio (child)</b>: un figlio è un nodo che ha un puntatore che lo collega al suo nodo padre.</td>
            <td>2, 10 e 6 sono figli di 7, 7 e 5 sono figli di 2 etc.</td>
        </tr>
        <tr>
            <td><b>Genitore (parent)</b>: il genitore di un nodo è il nodo dal quale si origina un arco che lo collega a quel
                nodo. In altre parole, è il nodo che punta al figlio.</td>
            <td>discorso inverso dei figli, 7 è il genitore di 2, 10 e 6, 5 è il genitore di 7 etc.</td>
        </tr>
        <tr>
            <td><b>Fratello (sibling)</b>: un fratello è un nodo che ha lo stesso genitore di un altro nodo.</td>
            <td>In questo caso i nodi 2, 10 e 6 sono fratelli, così come i nodi 5 ed 11</td>
        </tr>
        <tr>
            <td><b>Foglia (leaf)</b>: una foglia è un nodo che non ha figli (ovvero ha un puntatore nullo).</td>
            <td>In questo caso le foglie sono 2 (in nero), 10, 5, 11 e 4</td>
        </tr>
        <tr>
            <td><b>Livello</b>: il livello di un nodo è la sua distanza dalla radice. Il nodo radice ha livello 0, i
                suoi figli hanno livello 1, i figli dei figli hanno livello 2 e così via.</td>
            <td>2 (in rosso) ha livello 0, 7 e 5 livello 1, 2, 10, 6 e 9 livello 2 e 5, 11 e 4 livello 3</td>
        </tr>
        <tr>
            <td><b>Sottoalbero</b>: un sottoalbero è un albero che ha un nodo come radice e tutti i suoi discendenti.
            </td>
            <td>ogni nodo all'interno dell'albero è un sottoalbero. 7 è un sottoalbero in cui è lui stesso la root, così come 5, 6 ed anche le foglie (sono sotto alberi con solo la root, cioè se stessi)</td>
        </tr>
        <tr>
            <td><b>Altezza</b>: l'altezza di un albero è la lunghezza del cammino più lungo dalla radice a qualsiasi
                foglia nell'albero. In altre parole, l'altezza è il numero massimo di livelli di nodi nell'albero.</td>
            <td>In questo caso, l'altezza dell'albero è 4 (esempio di percorso: 2 -> 5 -> 9 -> 4)</td>
        </tr>
    </tbody>
</table>

<h2>Come attraversare una struttura ad albero:</h2>
Di seguito vengono riportate le metodologie di percorrenza di una struttura dati ad albero, con il relativo percorso svolto per la casistica in oggetto, in riferimento all'immagine di cui sopra.<br/><br/>
<ul>
<li>
<b>Depth-first search (DFS)</b>: la DFS è una tecnica di percorrenza che visita prima i nodi più profondi dell'albero. Esistono tre diverse strategie per effettuare la DFS: pre-order traversal, post-order traversal e in-order traversal (vedi sotto per maggiori dettagli).
</li><li>
<b>Breadth-first search (BFS)</b>: la BFS è una tecnica di percorrenza che visita prima tutti i nodi allo stesso livello, partendo dalla radice e proseguendo con i suoi figli, poi passando al livello successivo. La BFS utilizza una coda per mantenere traccia dei nodi da visitare.<br/>
<b>Path: 2 (root), 7, 5, 2, 10, 6, 9, 5, 11, 4</b>
</li><li>
<b>In-order traversal</b>: l'in-order traversal è una tecnica di percorrenza che visita prima il sottoalbero sinistro, poi la radice e infine il sottoalbero destro. L'in-order traversal viene spesso utilizzata per stampare i nodi dell'albero in ordine crescente (o decrescente) di valore.<br/>
<b>Path: 2, 7, 10, 5, 6, 11, 2 (root), 4, 9, 5</b>
</li><li>
<b>Pre-order traversal</b>: la pre-order traversal è una tecnica di percorrenza che visita prima la radice, poi il sottoalbero sinistro e infine il sottoalbero destro. La pre-order traversal viene spesso utilizzata per copiare un albero o per calcolare l'espressione polacca inversa.<br/>
<b>Path: 2 (root), 7, 2, 10, 6, 5, 11, 5, 9, 4</b>
</li><li>
<b>Post-order traversal</b>: la post-order traversal è una tecnica di percorrenza che visita prima il sottoalbero sinistro, poi il sottoalbero destro e infine la radice. La post-order traversal viene spesso utilizzata per eliminare un albero o per calcolare l'espressione polacca inversa.<br/>
<b>Path: 2, 10, 5, 11, 6, 7, 4, 9, 5, 2 (root)</b>
</li>
</ul>