<h1>Algoritmi Greedy</h1>
<h2>Cosa sono</h2>
Gli algoritmi greedy sono un tipo di algoritmo di ricerca che prendono decisioni localmente ottimali in ogni passo dell'algoritmo, senza considerare l'effetto globale delle decisioni. In altre parole, <b><i>un algoritmo greedy seleziona l'opzione che sembra essere la migliore in quel momento, senza preoccuparsi di ciò che succederà in futuro</b></i>.
<br/><br/>
Gli algoritmi greedy spesso utilizzano una <b>funzione euristica</b> per selezionare la decisione ottimale in ogni passo. Una funzione euristica è una funzione che cerca di fornire una stima della bontà o della qualità di una soluzione, senza fornire una garanzia sulla sua accuratezza. La funzione euristica valuta la soluzione in base ad alcune proprietà del problema e restituisce un valore numerico che indica quanto quella soluzione è "buona" rispetto ad altre soluzioni.
<br/><br/>
Un algoritmo greedy non garantisce sempre di trovare la soluzione ottimale al problema, ma spesso fornisce soluzioni vicine all'ottimalità in tempi molto rapidi. In alcuni casi, un algoritmo greedy può fornire la soluzione esatta se il problema soddisfa alcune proprietà matematiche particolari.
<br/><br/>
La progettazione di un algoritmo greedy richiede di trovare una regola euristica che consenta di prendere decisioni localmente ottimali in ogni passo dell'algoritmo. La scelta di questa regola dipende dal problema specifico che si sta affrontando e dalla struttura dei dati che lo descrivono.
Quindi la chiave per la soluzione di questi problemi è la progettazione di una regola euristica che consenta di prendere decisioni localmente ottimali in ogni passo dell'algoritmo.

<h2>Quando utilizzarli</h2>
L'utilizzo di un algoritmo greedy dipende dal tipo di problema che si sta affrontando e dalle caratteristiche del problema stesso. Tuttavia, esistono alcune situazioni in cui l'utilizzo di un algoritmo greedy può essere particolarmente efficace. Ecco alcuni esempi:
<br/><br/>
<ol>
<li>
<b>Il problema ammette una soluzione ottimale che può essere costruita gradualmente selezionando le scelte localmente migliori in ogni passo</b>. Questo è il caso, ad esempio, del problema del cammino minimo (shortest path) o del problema dell'albero di copertura minimo (minimum spanning tree).
</li>
<li>
<b>Il problema è composto da sotto-problemi indipendenti tra loro, cioè la soluzione ottimale del problema globale può essere ottenuta combinando le soluzioni ottime dei sotto-problemi locali</b>. Questo è il caso, ad esempio, del problema dello zaino (knapsack) o del problema dell'insieme indipendente massimo.
</li>
<li>
<b>Il problema presenta una struttura a matrice e richiede la selezione di un sottoinsieme di righe e colonne della matrice tale che il valore totale sia massimo o minimo</b>. Questo è il caso, ad esempio, del problema di assegnamento (assignment problem) o del problema del commesso viaggiatore (traveling salesman problem).
</li>
<li>
<b>Il problema richiede la selezione di un sottoinsieme di elementi con vincoli di cardinalità, cioè bisogna selezionare esattamente k elementi</b>. Questo è il caso, ad esempio, del problema del sottoinsieme di somma massima con cardinalità fissata (fixed-size subset sum problem).
</li>
<li>
<b>Il problema richiede la selezione di un sottoinsieme di elementi con vincoli di costo, cioè bisogna selezionare esattamente k elementi con il costo minimo possibile</b>. Questo è il caso, ad esempio, del problema della selezione di elementi con il minimo costo totale.
</li>
</ol>
<br/>
In generale, l'uso di un algoritmo greedy è consigliabile quando è possibile identificare una regola euristica che garantisce la scelta di soluzioni localmente ottimali, e quando la soluzione ottimale del problema globale può essere ottenuta combinando le soluzioni ottime dei sotto-problemi locali. Tuttavia, bisogna sempre considerare se la soluzione ottenuta dall'algoritmo greedy è effettivamente ottima per il problema specifico che si sta affrontando.

<h2>Quando NON utilizzarli</h2>
<ul>
<li><b>Quando non esiste una soluzione ottimale locale</b>: se non esiste una soluzione locale ottimale, allora un algoritmo greedy potrebbe non portare a una soluzione complessivamente ottimale.
</li><li><b>Quando la soluzione ottimale richiede di esplorare tutte le possibilità</b>: se la soluzione ottimale richiede di esplorare tutte le possibilità, allora un algoritmo greedy potrebbe non essere in grado di trovare la soluzione ottimale.
</li><li><b>Quando l'ordine di scelta delle opzioni è importante</b>: se l'ordine di scelta delle opzioni è importante per la soluzione ottimale, allora un algoritmo greedy potrebbe non essere in grado di trovare la soluzione ottimale.
</li><li><b>Quando ci sono vincoli complessi sulle scelte</b>: se ci sono vincoli complessi sulle scelte, allora un algoritmo greedy potrebbe non essere in grado di soddisfare tutti i vincoli.
</li><li><b>Quando la funzione obiettivo non è monotona</b>: se la funzione obiettivo non è monotona, ovvero se l'aggiunta di una nuova scelta non porta sempre a un miglioramento della soluzione, allora un algoritmo greedy potrebbe non essere in grado di trovare la soluzione ottimale.</li>
</ul>

<h2>Come implementarli</h2>
in generale, l'implementazione di un algoritmo greedy prevede i seguenti passaggi:
<br/><br/>
<ol>
<li>
<b>Identificare la struttura del problema</b>: prima di iniziare a scrivere l'algoritmo, è importante capire la struttura del problema e identificare le caratteristiche che lo rendono adatto per un approccio greedy.
</li><li>
<b>Definire la funzione obiettivo</b>: l'algoritmo greedy richiede una funzione obiettivo che fornisce una misura della "bontà" di una soluzione. La funzione obiettivo deve essere definita in modo da essere massimizzata o minimizzata, a seconda del problema.
</li><li>
<b>Identificare la regola di scelta greedy (funzioe euristica)</b>: l'algoritmo greedy si basa su una regola di scelta che seleziona la soluzione migliore in un dato momento. È importante identificare la regola di scelta in modo da selezionare la soluzione migliore in modo efficiente.
</li><li>
<b>Implementare l'algoritmo</b>: una volta definita la funzione obiettivo e la regola di scelta greedy, è possibile implementare l'algoritmo. L'algoritmo greedy utilizza un loop che seleziona la soluzione migliore in ogni iterazione, aggiornando la soluzione corrente fino a quando non si raggiunge la soluzione finale.
</li><li>
<b>Valutare la soluzione</b>: dopo aver implementato l'algoritmo, è importante valutare la soluzione prodotta dallo stesso e verificarne la bontà in rapporto alla soluzione ottimale o alle specifiche del problema.
</li></ol>

<h2>Principali problemi in cui vengono utilizzati</h2>
<ul>
<li>Problema del cammino minimo (shortest path)
</li><li>Problema dell'albero di copertura minimo (minimum spanning tree)
</li><li>Problema dello zaino (knapsack)
</li><li>Problema dell'insieme indipendente massimo (Maximum Independent Set Problem)
</li><li>Problema di assegnamento (assignment problem)
</li><li>Problema del commesso viaggiatore (traveling salesman problem)
</li><li>Problema del sottoinsieme di somma massima (subset sum)
</li><li>Selezione di elementi con il minimo costo totale (Minimum Cost Selection Problem)</li>
</ul>