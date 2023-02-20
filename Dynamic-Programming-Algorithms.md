<h1>Dynamic Programming Algorithms</h1>
<h2>Cosa sono</h2>
La dynamic programming è una tecnica di risoluzione di problemi che utilizza la suddivisione del problema in sottoproblemi più piccoli e la risoluzione di questi sottoproblemi per trovare la soluzione al problema originale. La caratteristica fondamentale della dynamic programming è che i sottoproblemi hanno proprietà di sovrapposizione e di ottimalità.
<br/><br/>
La sovrapposizione dei sottoproblemi si verifica quando <b>più sottoproblemi simili devono essere risolti più volte</b>, come ad esempio nel caso della ricerca del percorso più breve in un grafo. In questo caso, il percorso più breve tra due nodi può essere usato come sottoproblema per risolvere il problema più grande di trovare il percorso più breve tra due nodi qualsiasi del grafo.
<br/><br/>
La proprietà di ottimalità implica che <b>la soluzione del problema più grande è ottenuta combinando le soluzioni ottimali dei sottoproblemi</b>. Ad esempio, se vogliamo trovare il percorso più breve tra due nodi di un grafo, possiamo combinare i percorsi più brevi tra i nodi intermedi fino a raggiungere la destinazione finale.
<br/><br/>
La dynamic programming può essere implementata utilizzando due approcci principali: il metodo top-down, noto anche come memoization, e il metodo bottom-up.
<br/><br/>
Nel <b>metodo top-down</b>, si parte dal problema più grande e si risolvono i sottoproblemi in modo ricorsivo. In questo approccio, vengono salvati i risultati dei sottoproblemi già risolti in una tabella, in modo da evitare il ricalcolo ogni volta che il sottoproblema si presenta nuovamente. Questa tecnica è particolarmente utile quando il numero di sottoproblemi da risolvere è relativamente piccolo.
<br/><br/>
Nel metodo <b>bottom-up</b>, invece, si risolvono prima i sottoproblemi più piccoli e si combinano le soluzioni per ottenere quella del problema più grande. In questo approccio, i sottoproblemi vengono risolti in modo iterativo, partendo dai problemi più piccoli fino a risolvere il problema più grande. Questa tecnica è particolarmente utile quando il numero di sottoproblemi da risolvere è molto grande.

<h2>Quando utilizzarli</h2>
Per poter applicare l'approccio dynamic programming, è necessario che il problema rispetti i seguenti requisiti:<br/><br/>
<ul>
<li><b>Sovrapposizione dei sottoproblemi</b>: il problema deve poter essere suddiviso in sottoproblemi più piccoli che si sovrappongono. Ciò significa che la soluzione di un sottoproblema può essere utilizzata per risolvere altri sottoproblemi simili.
</li><li><b>Proprietà dell'ottimalità</b>: il problema deve soddisfare la proprietà dell'ottimalità, ovvero la soluzione ottimale del problema completo deve dipendere dalle soluzioni ottimali dei sottoproblemi.
</li><li><b>
Memorizzazione delle soluzioni</b>: le soluzioni dei sottoproblemi devono essere memorizzate in una tabella o in una matrice. In questo modo, le soluzioni possono essere riutilizzate durante la risoluzione di sottoproblemi successivi.
</li><li><b>
Scelta della strategia di risoluzione</b>: deve essere scelta una strategia di risoluzione per combinare le soluzioni dei sottoproblemi. Ad esempio, la strategia può essere quella di massimizzare o minimizzare una funzione obiettivo.
</li>
</ul>


<h2>Quando NON utilizzarli</h2>
<ul>
<li><b>Problemi di ricerca pura</b>: la dynamic programming è particolarmente utile per risolvere problemi di ottimizzazione in cui è necessario trovare la soluzione ottimale. Tuttavia, se il tuo problema consiste nella ricerca di una soluzione senza l'obiettivo di massimizzare o minimizzare una funzione obiettivo, la dynamic programming potrebbe non essere appropriata.
</li><li><b>
Problemi di dimensioni ridotte</b>: se il tuo problema è di dimensioni ridotte, potrebbe non essere necessario utilizzare la dynamic programming per risolverlo. In questo caso, altri approcci come la ricerca esaustiva o l'utilizzo di algoritmi greedy potrebbero essere più appropriati.
</li><li><b>
Problemi che richiedono l'ordinamento</b>: se il tuo problema richiede l'ordinamento degli elementi, la dynamic programming potrebbe non essere la scelta migliore. In questo caso, altri algoritmi di ordinamento potrebbero essere più efficaci.
</li><li><b>
Problemi di complessità elevata</b>: se il tuo problema è di complessità elevata e richiede l'utilizzo di risorse computazionali considerevoli, la dynamic programming potrebbe non essere la scelta migliore. In questo caso, altri approcci come l'ottimizzazione vincolata o l'ottimizzazione stocastica potrebbero essere più appropriati.
</li><li><b>
Problemi non ripetitivi</b>: se il tuo problema non presenta una struttura ripetitiva, la dynamic programming potrebbe non essere la scelta migliore. In questo caso, potrebbe essere necessario utilizzare approcci più specifici per risolvere il problema.
</li>
</ul>

<h2>Come implementarli</h2>
<ol>
<li><b>Identificare la struttura ripetitiva del problema</b>: la dynamic programming è particolarmente utile per risolvere problemi che presentano una struttura ripetitiva. Pertanto, il primo passo per utilizzare l'approccio dynamic programming è identificare la struttura ripetitiva del problema.

</li><li><b>Definire la funzione di costo</b>: la funzione di costo è una funzione che definisce il costo della soluzione per un determinato sottoproblema. La funzione di costo può essere definita in base agli obiettivi del problema. Ad esempio, se il problema consiste nel trovare la soluzione ottimale, la funzione di costo deve essere definita in modo da massimizzare o minimizzare la funzione obiettivo.

</li><li><b>Identificare i sottoproblemi</b>: una volta che la struttura ripetitiva del problema è stata identificata e la funzione di costo è stata definita, è possibile identificare i sottoproblemi del problema. I sottoproblemi sono problemi più piccoli che possono essere risolti in modo indipendente e che possono essere combinati per trovare la soluzione del problema completo.

</li><li><b>Definire la relazione di ricorrenza</b>: la relazione di ricorrenza è una relazione matematica che collega la soluzione di un sottoproblema alla soluzione di altri sottoproblemi più piccoli. La relazione di ricorrenza può essere definita in base alla struttura ripetitiva del problema e alla funzione di costo.

</li><li><b>Implementare la memorizzazione</b>: per evitare di dover risolvere lo stesso sottoproblema più volte, è possibile memorizzare le soluzioni dei sottoproblemi in una tabella o in una matrice. In questo modo, le soluzioni possono essere riutilizzate durante la risoluzione di sottoproblemi successivi.

</li><li><b>Implementare la risoluzione dei sottoproblemi</b>: una volta che la memorizzazione è stata implementata, è possibile risolvere i sottoproblemi in modo iterativo, utilizzando la relazione di ricorrenza per combinare le soluzioni dei sottoproblemi più piccoli.

</li><li><b>Determinare la soluzione del problema completo</b>: una volta che tutti i sottoproblemi sono stati risolti, è possibile determinare la soluzione del problema completo combinando le soluzioni dei sottoproblemi più piccoli.

</li><li><b>Ottimizzare l'implementazione</b>: per ottimizzare l'implementazione dell'approccio dynamic programming, è possibile utilizzare diverse tecniche, come la riduzione della complessità temporale e spaziale, l'utilizzo di algoritmi più efficienti e la parallelizzazione dell'algoritmo.
</li>
</ol>

<h2>Principali problemi in cui vengono utilizzati</h2>
Di seguito un elenco dei principali problemi risolti utilizzando la Dynamic Programming<br/><br/>
<ul>
<li>Problema dello zaino (Knapsack problem)
</li><li>Problema del commesso viaggiatore (Travelling Salesman Problem)
</li><li>Algoritmo di Dijkstra per trovare il cammino più breve in un grafo
</li><li>Algoritmo di Floyd-Warshall per trovare tutti i cammini più brevi in un grafo pesato
</li><li>Problema della somma massima di sottosequenze (Maximum Subarray Problem)
</li><li>Problema della segmentazione di una sequenza in sotto-sequenze (Sequence Segmentation Problem)
</li><li>Problema della suddivisione in segmenti (Segmentation Problem)
</li><li>Problema del cammino minimo a più scelte (Minimum Cost Path with K choices)
</li><li>Problema dell'incrocio di parole (Word Wrap Problem)
</li><li>Problema di pianificazione di attività multiple (Multiple Activity Scheduling Problem)
</li><li>Problema della successione di Fibonacci (Fibonacci Sequence Problem)</li>
</ul>