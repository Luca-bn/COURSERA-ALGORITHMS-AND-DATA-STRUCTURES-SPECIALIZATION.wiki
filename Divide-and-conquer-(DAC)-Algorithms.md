<h1>Algoritmi Divide-and-conquer (DAC)</h1>
<h2>Cosa sono</h2>
I Divide-and-conquer Algorithms (DAC) sono un paradigma di progettazione di algoritmi che consiste nella suddivisione di un problema in sottoproblemi più piccoli, risolvibili in modo indipendente. Questi sottoproblemi sono poi combinati per risolvere il problema originale.

Il processo di DAC prevede tre fasi:
<ol>
<li><b>Divide</b>: Dividere il problema in sottoproblemi più piccoli e più gestibili. Questa fase è spesso implementata in modo ricorsivo, in cui il problema originale viene diviso in sottoproblemi sempre più piccoli fino a quando questi ultimi possono essere risolti facilmente.
</li><li><b>Conquer</b>: Risolvere i sottoproblemi in modo indipendente utilizzando la stessa strategia di DAC. Questa fase prevede l'applicazione dell'algoritmo di base per risolvere i sottoproblemi più piccoli.
</li><li><b>Combine</b>: Combinare le soluzioni dei sottoproblemi per ottenere la soluzione del problema originale.
</li></ol>
L'efficienza di un algoritmo basato su DAC dipende dalla sua capacità di dividere il problema in sottoproblemi che possono essere risolti in modo indipendente. In generale, l'efficienza degli algoritmi basati su DAC è di tipo O(n log n), dove n è la dimensione del problema.
<br/><br/>
In sintesi, gli algoritmi DAC sfruttano la suddivisione di un problema in sottoproblemi più piccoli per ottenere una soluzione più efficiente e gestibile. La suddivisione del problema avviene in modo ricorsivo e i sottoproblemi sono risolti utilizzando la stessa strategia di DAC. La combinazione delle soluzioni dei sottoproblemi permette di ottenere la soluzione del problema originale.

<h2>Quando utilizzarli</h2>
Per determinare se utilizzare o meno un approccio DAC per la risoluzione di un problema, è necessario che quest'ultimo presenti le seguenti caratteristiche:<br/><br/>
<ul>
<li>Il problema può essere suddiviso in sotto-problemi più piccoli e indipendenti.</li>
<li>La combinazione dei sotto-problemi può essere eseguita in modo efficiente.</li>
<li>La soluzione dei sotto-problemi può essere eseguita in modo parallelo.</li>
<li>Il problema ha una struttura ricorsiva, ovvero può essere diviso in sotto-problemi ripetutamente fino ad arrivare a problemi base che possono essere risolti in modo diretto.</li>
<li>Il problema ha una soluzione ottima basata sulla soluzione ottima dei sotto-problemi.</li>
</ul>
Quindi i punti da considerare quando si valuta se utilizzare DAC come approccio sono:<br/><br/>
<ul>
<li><b>Dimensione del problema</b>: se il problema è di grandi dimensioni, l'utilizzo di DAC potrebbe migliorare la complessità computazionale rispetto ad altri approcci.
</li><li><b>Struttura del problema</b>: il problema deve avere una struttura che consenta di suddividerlo in sotto-problemi più piccoli che possono essere risolti in modo indipendente e combinati per ottenere la soluzione del problema originale.
</li><li><b>Complessità della combinazione dei sotto-problemi</b>: la combinazione dei risultati dei sotto-problemi deve essere efficiente, altrimenti l'utilizzo di DAC potrebbe non portare a un miglioramento della complessità computazionale.
</li><li><b>Presenza di parallelismo</b>: se il problema può essere risolto in modo parallelo, l'utilizzo di DAC potrebbe migliorare l'efficienza computazionale.
</li><li><b>Possibilità di implementare i sotto-problemi in modo efficiente</b>: i sotto-problemi devono essere implementati in modo efficiente per ottenere un miglioramento della complessità computazionale complessiva.</li>
</ul>

<h2>Quando NON utilizzarli</h2>
Di seguito vengono elencati alcuni casi in cui sarebbe bene evitare l'utilizzo dell'approccio DAC:<br/><br/>
<ul>
<li><b>Quando la soluzione del problema richiede la conoscenza dell'intero input</b>: gli algoritmi DAC suddividono il problema in sotto-problemi più piccoli, che possono essere risolti in modo indipendente. Ciò significa che l'approccio DAC è utile quando la soluzione del problema può essere ottenuta combinando le soluzioni dei sotto-problemi. Tuttavia, se la soluzione del problema richiede la conoscenza dell'intero input, l'approccio DAC non è adatto.
</li><li><b>Quando la complessità di combinazione delle soluzioni dei sotto-problemi è alta</b>: se la complessità di combinazione delle soluzioni dei sotto-problemi è alta, l'approccio DAC può non essere efficiente, poiché richiede un tempo di combinazione elevato e potrebbe richiedere troppo tempo per risolvere il problema originale.
</li><li><b>Quando i sotto-problemi non sono indipendenti</b>: se i sotto-problemi non sono indipendenti, l'approccio DAC potrebbe non essere applicabile. Ad esempio, se la soluzione di un sotto-problema dipende dal risultato di un altro sotto-problema, non è possibile risolvere i sotto-problemi in modo indipendente.
</li><li><b>Quando la dimensione dei sotto-problemi è troppo piccola</b>: se la dimensione dei sotto-problemi è troppo piccola, l'approccio DAC può non essere efficiente, poiché il tempo di suddivisione e combinazione dei sotto-problemi potrebbe diventare significativo rispetto al tempo di risoluzione del problema originale.</li>
</ul>

<h2>Come implementarli</h2>
<ol>
<li>
<b>Identificare il problema</b>: In primo luogo, è necessario identificare il problema che si vuole risolvere e capire se può essere suddiviso in sottoproblemi più piccoli e risolti in modo indipendente.
</li>
<li>
<b>Definire le fasi del DAC</b>: Una volta identificati i sottoproblemi, è possibile definire le tre fasi del DAC: <b>Divide, Conquer e Combine</b>. Nella fase di Divide, si suddivide il problema in sottoproblemi più piccoli. Nella fase di Conquer, si risolvono i sottoproblemi in modo indipendente utilizzando la stessa strategia di DAC. Nella fase di Combine, si combinano le soluzioni dei sottoproblemi per ottenere la soluzione del problema originale.
</li>
<li>
<b>Implementare il codice ricorsivo</b>: Per implementare un algoritmo basato su DAC, spesso si utilizza un approccio ricorsivo. Il codice deve essere scritto in modo da suddividere il problema in sottoproblemi più piccoli fino a quando questi ultimi possono essere risolti facilmente. Inoltre, il codice deve contenere una condizione di terminazione per evitare la ricorsione infinita.
</li>
<li>
<b>Calcolare la complessità</b>: È importante calcolare la complessità dell'algoritmo per capire se la sua implementazione è vantaggiosa rispetto ad altre strategie di progettazione degli algoritmi.
</li>
<li>
<b>Testare l'algoritmo</b>: Infine, è necessario testare l'algoritmo utilizzando input diversi per verificare che funzioni correttamente e che la soluzione ottenuta sia corretta.
</li>
</ol>

<h2>Principali problemi in cui vengono utilizzati</h2>
Ci sono molti algoritmi basati su Divide-and-Conquer (DAC) utilizzati in vari campi della computer science e della matematica. Ecco alcuni dei principali algoritmi che utilizzano l'approccio DAC:<br/><br/>
<ul>
<li>
<b>Quicksort</b>: un algoritmo di ordinamento efficiente che utilizza il DAC per dividere un array in sottoarray più piccoli, ordinare i sottoarray e poi combinare i risultati.
</li>
<li>
<b>Mergesort</b>: un algoritmo di ordinamento stabile che utilizza il DAC per dividere un array in due metà, ordinare le due metà in modo ricorsivo e poi combinare i risultati.
</li>
<li>
<b>Binary search</b>: un algoritmo di ricerca efficiente che utilizza il DAC per dividere un array ordinato in due metà e quindi cercare il valore desiderato in una delle due metà.
</li>
<li>
<b>Strutture dati basate su alberi</b>: le strutture dati basate su alberi come gli alberi binari di ricerca, gli heap binari e gli alberi AVL utilizzano l'approccio DAC per inserire e cercare elementi nell'albero.
</li>
<li>
<b>Fast Fourier Transform (FFT)</b>: un algoritmo utilizzato per calcolare la trasformata di Fourier discreta di un insieme di dati, che utilizza l'approccio DAC per suddividere il calcolo in sotto-problemi più piccoli.
</li>
<li>
<b>Calcolo della potenza</b>: l'algoritmo Exponentiation by squaring utilizza l'approccio DAC per calcolare rapidamente la potenza di un numero intero.
</li>
<li>
<b>Calcolo del prodotto di matrici</b>: l'algoritmo di Strassen utilizza l'approccio DAC per calcolare il prodotto di matrici in modo efficiente.
</li>
<li>
<b>Geometria computazionale</b>: algoritmi come la ricerca del punto più vicino, la costruzione del diagramma di Voronoi e il calcolo del centroide di un insieme di punti utilizzano l'approccio DAC.
</li>
</ul>