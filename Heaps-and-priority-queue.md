<h1>Heap e Priority Queue</h1>
Una priority queue è una struttura dati che tiene traccia di un insieme di elementi, ciascuno dei quali ha associata una priorità. Gli elementi con priorità più alta vengono gestiti in modo prioritario, cioè vengono estratti o elaborati prima degli elementi con priorità inferiore.
<br/><br/>
Un heap è una struttura dati che può essere utilizzata per implementare una priority queue. Un heap è un albero binario completo in cui ogni nodo ha un valore maggiore (o uguale) di qualsiasi valore nei suoi nodi figli. <br/><br/>

Ci sono due tipi di heap:
<ul>
<li><b>Max heap</b>: in un max heap, ogni nodo ha un valore maggiore o uguale a qualsiasi valore nei suoi nodi figli. In altre parole, il nodo radice ha il valore massimo di tutto l'heap.</li>
<li><b>Min heap</b>: in un min heap, ogni nodo ha un valore minore o uguale a qualsiasi valore nei suoi nodi figli. In altre parole, il nodo radice ha il valore minimo di tutto l'heap.</li>
</ul>
<br/>
<table>
    <thead>
        <tr>
            <td><b>Esepio di heap valido</b></td>
            <td><b>Esepio di heap non valido</b></td>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><img src="https://user-images.githubusercontent.com/38851602/220431854-7c7fdff4-5b17-4fb5-b7a6-27036ae31b01.PNG" /></td>
            <td><img src="https://user-images.githubusercontent.com/38851602/220431857-f6150e07-d970-4e5e-809d-afa3337851b6.PNG" /></td>
        </tr>
    </tbody>
</table>

<br/>
Un heap può essere rappresentato tramite un array, in cui il primo elemento (in posizione 0) è la radice dell'albero, il secondo e il terzo elemento sono i figli del primo nodo, il quarto e il quinto elemento sono i figli del secondo nodo, e così via. <b>Questa rappresentazione garantisce che l'heap sia completo, cioè che tutti i livelli dell'albero siano riempiti con nodi</b>.
<br/><br/>
<table>
    <thead>
        <tr>
            <td colspan="22"><b>Rappresentazione Max-heap utilizzando un array di dimensione 10</b></td>
            <td><b>Rappresentazione ad albero</b></td>
        </tr>
    </thead>
    <tr>
        <td colspan="2"><b>Indice (i)</b></td>
        <td colspan="2"><b>0</b></td>
        <td colspan="2"><b>1</b></td>
        <td colspan="2"><b>2</b></td>
        <td colspan="2"><b>3</b></td>
        <td colspan="2"><b>4</b></td>
        <td colspan="2"><b>5</b></td>
        <td colspan="2"><b>6</b></td>
        <td colspan="2"><b>7</b></td>
        <td colspan="2"><b>8</b></td>
        <td colspan="2"><b>9</b></td>
        <td rowspan="5"><img src="https://user-images.githubusercontent.com/38851602/220429877-d7e7e683-92b2-48b2-9339-df6dba56d0a0.PNG" /></td>
    </tr>
    <tr>
        <td colspan="2"><b>Valore in array</b></td>
        <td colspan="2">42</td>
        <td colspan="2">29</td>
        <td colspan="2">18</td>
        <td colspan="2">14</td>
        <td colspan="2">7</td>
        <td colspan="2">18</td>
        <td colspan="2">12</td>
        <td colspan="2">11</td>
        <td colspan="2">13</td>
        <td colspan="2">-</td>
    </tr>
    <tr>
        <td colspan="2"><b>Parent <br/>[(i - 1) / 2]</b></td>
        <td colspan="2">-</td>
        <td colspan="2">42</td>
        <td colspan="2">42</td>
        <td colspan="2">29</td>
        <td colspan="2">29</td>
        <td colspan="2">18</td>
        <td colspan="2">18</td>
        <td colspan="2">14</td>
        <td colspan="2">14</td>
        <td colspan="2">-</td>
    </tr>
    <tr>
        <td colspan="2"><b>left child <br/>(2i + 1)</b></td>
        <td colspan="2">29</td>
        <td colspan="2">14</td>
        <td colspan="2">18</td>
        <td colspan="2">11</td>
        <td colspan="2">-</td>
        <td colspan="2">-</td>
        <td colspan="2">-</td>
        <td colspan="2">-</td>
        <td colspan="2">-</td>
        <td colspan="2">-</td>
    </tr>
    <tr>
        <td colspan="2"><b>right child <br/>(2i + 2)</b></td>
        <td colspan="2">18</td>
        <td colspan="2">7</td>
        <td colspan="2">12</td>
        <td colspan="2">13</td>
        <td colspan="2">-</td>
        <td colspan="2">-</td>
        <td colspan="2">-</td>
        <td colspan="2">-</td>
        <td colspan="2">-</td>
        <td colspan="2">-</td>
    </tr>
</table>

<br/>
Per effettuare l'inserimento di un nuovo elemento in un heap, si aggiunge il nuovo elemento alla fine dell'array e si esegue un'operazione chiamata <b>"bubble up" (o "sift up")</b>, in cui il nuovo elemento viene scambiato con il suo genitore finché il nuovo elemento ha una priorità maggiore del suo genitore. Per estrarre l'elemento con la priorità maggiore, si estrae il nodo radice, si sposta l'ultimo elemento dell'array al posto del nodo radice e si esegue un'operazione chiamata <b>"bubble down" (o "sift down")</b>, in cui il nuovo nodo radice viene scambiato con il figlio con priorità maggiore finché il nuovo nodo radice ha una priorità maggiore di entrambi i suoi figli.
<br/><br/>
Un'altra implementazione comune di priority queue è la lista ordinata, in cui gli elementi vengono mantenuti in un elenco ordinato in base alla loro priorità. L'inserimento di un nuovo elemento richiede di scorrere l'elenco finché non si raggiunge la posizione in cui l'elemento ha una priorità maggiore di quello precedente e minore di quello successivo. La rimozione dell'elemento con la priorità più alta o più bassa richiede di eliminare il primo o l'ultimo elemento dell'elenco, rispettivamente.<br/>
In questa sede tuttavia, non entreremo nel dettaglio di questo tipo di implementazione, ma presteremo maggiore attenzione all'implementazione tramite heap.
<br/><br/>
Di seguito, viene riportata una tabella con le principali operazioni possibili su una priority queue, con relativo runtime in base all'implementazione:<br/>
<table>
  <thead>
    <tr>
      <th>Operazione</th>
      <th>Heap (tempo di esecuzione)</th>
      <th>Lista ordinata (tempo di esecuzione)</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Inserimento di un elemento</td>
      <td>O(log n)</td>
      <td>O(n)</td>
    </tr>
    <tr>
      <td>Rimozione dell'elemento con la priorità più alta o più bassa</td>
      <td>O(log n)</td>
      <td>O(1) o O(n), a seconda della posizione dell'elemento nella lista</td>
    </tr>
    <tr>
      <td>Lettura dell'elemento con la priorità più alta o più bassa senza rimuoverlo</td>
      <td>O(1)</td>
      <td>O(1) o O(n), a seconda della posizione dell'elemento nella lista</td>
    </tr>
    <tr>
      <td>Modifica della priorità di un elemento esistente</td>
      <td>O(log n)</td>
      <td>O(n), perché richiede di rimuovere e reinserire l'elemento nella lista ordinata</td>
    </tr>
  </tbody>
</table>

In generale, l'implementazione di heap è più efficiente per le operazioni di inserimento e rimozione dell'elemento con la priorità più alta o più bassa, ma meno efficiente per la modifica della priorità di un elemento esistente. L'implementazione di lista ordinata è più efficiente per la modifica della priorità di un elemento esistente, ma meno efficiente per le operazioni di inserimento e rimozione.

<h2>Mantenere l'heap bilanciato e ordinato</h2>

Per mantenere l'heap di una priority queue ordinato e bilanciato, vengono utilizzati due principali metodi: "heapify up" e "heapify down".

Il metodo <b>"heapify up"</b> viene utilizzato quando viene effettuato un inserimento di un nuovo elemento nell'heap. In pratica, l'algoritmo inserisce il nuovo elemento alla fine dell'heap e poi lo confronta con il suo genitore. Se l'elemento è più grande (o più piccolo, a seconda della politica di priorità) del genitore, viene scambiato con il genitore. Questo processo viene ripetuto finché l'elemento non si trova in una posizione corretta rispetto al suo genitore.

Il metodo <b>"heapify down"</b> viene utilizzato quando viene effettuata la rimozione dell'elemento di massima priorità (o di minima priorità, a seconda della politica di priorità). In pratica, l'algoritmo rimuove l'elemento radice e lo sostituisce con l'ultimo elemento nell'heap. Successivamente, confronta il nuovo elemento radice con i suoi figli e, se necessario, lo scambia con il figlio più grande (o più piccolo, a seconda della politica di priorità). Questo processo viene ripetuto finché l'elemento non si trova in una posizione corretta rispetto ai suoi figli.

In entrambi i casi, il processo di "heapify" richiede un tempo di esecuzione proporzionale all'altezza dell'heap, che è <b>O(log n)</b>, dove n è il numero di elementi nell'heap. Questo è ciò che garantisce l'efficienza dell'implementazione di heap per le operazioni di inserimento e rimozione dell'elemento di massima (o minima) priorità.

<h2>Implementazione</h2>
<ol>
<li>
<b>Definire la classe "HeapPriorityQueue"</b> che rappresenterà la nostra coda di priorità basata su heap. Questa classe dovrà contenere almeno un array "heap" che rappresenta il nostro heap.
</li>
<li>
<b>Definire il metodo "size"</b> per restituire la dimensione corrente della coda di priorità, che sarà uguale alla lunghezza dell'array "heap".
</li>
<li>
<b>Definire il metodo "isEmpty"</b> per controllare se la coda di priorità è vuota. Ciò avverrà quando la dimensione della coda è uguale a zero.
</li>
<li>
<b>Definire il metodo "insert"</b> per inserire un nuovo elemento nella coda di priorità. Inseriremo l'elemento all'ultimo posto dell'array "heap", poi richiameremo il metodo "heapifyUp" per assicurarci che il nuovo elemento venga posizionato correttamente nell'heap.
</li>
<li>
<b>Definire il metodo "heapifyUp"</b> per sistemare un elemento nel suo posto giusto nell'heap dopo che è stato inserito. Il metodo confronta l'elemento appena inserito con il suo genitore (se esiste) e li scambia se necessario, finché l'elemento non raggiunge la sua posizione corretta nell'heap.
</li>
<li>
<b>Definire il metodo "remove"</b> per rimuovere e restituire l'elemento con la priorità più alta nella coda di priorità. Per far ciò, sostituiremo l'elemento nella radice dell'heap con l'ultimo elemento, poi richiameremo il metodo "heapifyDown" per posizionare il nuovo elemento nella sua posizione corretta nell'heap.
</li>
<li>
<b>Definire il metodo "heapifyDown"</b> per posizionare un elemento nella sua posizione corretta nell'heap dopo che l'elemento nella radice dell'heap è stato rimosso. Il metodo confronta l'elemento appena posizionato con i suoi figli (se esistono) e li scambia se necessario, finché l'elemento non raggiunge la sua posizione corretta nell'heap.
</li>
<li>
<b>Definire il metodo "peek"</b> per restituire l'elemento con la priorità più alta senza rimuoverlo dalla coda di priorità. Ciò corrisponde all'elemento nella radice dell'heap.
</li>
<li>
<b>Implementare il costruttore della classe "HeapPriorityQueue"</b>, che inizializza l'array "heap" con una certa dimensione e la dimensione corrente della coda di priorità con zero.
</li>
</ol>

<h2>Pseudocodice</h2>
    
    Class HeapPriorityQueue:
       Array heap
       Integer currentSize
    
    Method size():
        Return currentSize
    
    Method isEmpty():
        Return currentSize == 0
    
    Method insert(element):
        heap[currentSize] = element
        currentSize += 1
        heapifyUp(currentSize - 1)
    
    Method heapifyUp(index):
        parentIndex = (index - 1) / 2
        if index > 0 and heap[index] > heap[parentIndex]:
            Swap heap[index] with heap[parentIndex]
            heapifyUp(parentIndex)
    
    Method remove():
        highestPriority = heap[0]
        heap[0] = heap[currentSize - 1]
        currentSize -= 1
        heapifyDown(0)
        Return highestPriority
    
    Method heapifyDown(index):
        leftChildIndex = 2 * index + 1
        rightChildIndex = 2 * index + 2
        largestIndex = index
        if leftChildIndex < currentSize and heap[leftChildIndex] > heap[largestIndex]:
            largestIndex = leftChildIndex
        if rightChildIndex < currentSize and heap[rightChildIndex] > heap[largestIndex]:
            largestIndex = rightChildIndex
        if largestIndex != index:
            Swap heap[index] with heap[largestIndex]
            heapifyDown(largestIndex)
    
    Method peek():
        Return heap[0]
    
    Constructor(size):
        heap = new Array(size)
        currentSize = 0