<h1>Introduzione agli algoritmi</h1>
<h2>Cos'è un algoritmo</h2>
<p>
Per algoritmo si intende una successione di istruzioni per risolvere un problema, cioè per ottenere un preciso risultato a partire da un certo numero di dati iniziali.
</p>

<h2>Quali sono le proprietà di un algoritmo</h2>
<ul>
   <li>Deve terminare dopo un tempo finito;</li>
   <li>Deve produrre almeno un output;</li>
   <li>Può accettare 0 o più parametri in input;</li>
   <li>Deve essere deterministico (deve restituire lo stesso output utilizzando lo stesso input);</li>
   <li>Ogni step deve essere efficace (ogni step deve fare qualcosa).</li>
</ul>

<h2>Alcuni esempi di tipologie di algoritmi</h2>
<ul>
   <li><b>Brute Force / Naive Algorithm</b>: il più semplice approccio per la risoluzione di un problema (Il primo approccio che viene trovato quando si affronta un problema);</li>
   <li><b>Greedy Algorithm</b>: In questo tipo di approccio, la soluzione viene costruita pezzo dopo pezzo prendendo di volta in volta la soluzione "migliore";</li>
   <li><b>Divide and Conquer Algorithm</b>: Questo approccio consiste nel dividere un problema in problemi più piccoli dello stesso tipo e unire poi le soluzioni per ottenere la soluzione al problema iniziale;</li>
   <li><b>Dynamic Programming Algorithm</b>: Questo approccio consiste nel riutilizzare le soluzioni già trovate al fine di evitare calcoli per la stessa parte del problema.</li>
...
</ul>

<h1>Come progettare un algoritmo</h1>
<h2>STEP 1: Soddisfare i prerequisiti</h2>
Prima di iniziare a progettare un algoritmo, è necessario che i seguenti prerequisiti siano rispettati e siano ben chiari e definiti:
<ol>
<li>Il <b>problema</b> da risolvere con l'algoritmo;</li>
<li>I <b>vincoli</b> da rispettare;</li>
<li>L'<b>Input</b> da utilizzare per la risoluzione del problema;</li>
<li>L'<b>output</b> atteso alla risoluzione del problema;</li>
<li>Che la <b>soluzione</b> del problema rispetti i vincoli imposti.</li>
</ol>
<h2>STEP 2: Progettare l'algoritmo</h2>
Una volta soddisfatti i prerequisiti succitati, si può passare alla progettazione vera e propria dell'algoritmo.<br/>
<br/>Il primo step in fase di progettazione consiste sicuramente nell'analizzare attentamente il problema da risolvere. In questa fase può essere utile cercare di classificare il problema in modo da individuare la soluzione migliore per la casistica in oggetto.<br/>
Di seguito vengono esposte alcune tipologie di classificazione:
<h3>Classificazione per metodologia di implementazione:</h3>
<ol>
<li><b>Ricorsivi o Iterativi:</b> I primi sono algoritmi che richiamano se stessi fino al raggiungimento di una condizione di base che ferma la ricorsione. I secondi invece, utilizzano loop e / o strutture dati come stack e queue per risolvere il problema. Tutte le soluzioni ricorsive possono essere implementate in modo iterativo e viceversa.</li>
<li><b>Esatti o per approssimazione:</b> Per esatti si intendono quegli algoritmi capaci di trovare una soluzione ottimale per ogni tipologia di problema. Per tutti quei problemi per i quali invece non è possibile trovare una soluzione ottimale, si utilizzano gli algoritmi per approssimazione. Un esempio in questo caso sono i problemi NP-complete, per i quali non esistono algoritmi esatti e quindi si utilizzano algoritmi per approssimazione.</li>
<li><b>Seriali / paralleli / distribuiti:</b> Negli algoritmi seriali, ogni istruzione è eseguita in modo sequenziale, mentre in quelli paralleli il problema viene suddiviso in sotto-problemi ed eseguito in modo parallelo appunto. Se un algoritmo parallelo è distribuito su macchine differenti, questo viene definito distribuito.</li>
</ol>
<h3>Classificazione per tipologia</h3>
Per tipologia si intendono gli approcci <b>Greedy, Divide and conquer, Dynamic Programming, Linear Programming, Reduction</b> etc..
<br/><b>NB:</b> questi argomenti non vengono approfonditi in questa sezione, ma sono trattati in altre pagine apposite.
<h3>Classificazione per metodologia di progettazione</h3>
Esistono principalmente 2 tipologie in questo caso:
<ul>
<li><b>Top-Down:</b> in questo caso un problema più grande viene suddiviso in problemi più piccoli e si continua in questo modo fino ad arrivare alla risoluzione del problema complesso.</li>
<li><b>Bottom-Up:</b> con questo approccio vengono risolte alcune parti di un problema complesso le quali vengono poi combinate insieme per ottenere il programma completo.</li>
</ul>
Una volta classificato il problema, si può passare alla fase di design, in cui l'obiettivo è quello di definire il comportamento dell'algoritmo ad alto livello. In questa fase, non bisogna specificare dettagli implementativi (ad esempio quali strutture dati utilizzare etc.), ma solo il suo comportamento e gli step da eseguire (ed in quale ordine).
<br/>
In questa fase è utile cercare di analizzare la complessità dell'algoritmo in termini di <b>time e space complexity</b> in modo da individuare eventuali punti critici e provare (qualora fosse possibile) a correggerli e/o ottimizzarli.<br/><br/>
A questo punto si può andare ad affinare l'algoritmo aggiungendo man mano sempre più dettagli fino a che l'algoritmo finale non ha preso forma. (anche in questo caso, è opportuno sempre analizzare time e space complexity in modo da scegliere i dettagli implementativi migliori da utilizzare per la casistica in oggetto).
<br/><br/>
L'ultimo step in fase di progettazione consiste nella <b>revisione</b> dell'algoritmo. Qui oltre a verificare che tutto sia corretto (che ad esempio vengano gestiti in modo corretto i "corner cases", vengano rispettati tutti i vincoli etc.), si cerca di analizzare l'algoritmo nel suo insieme, verificando ad esempio, se questo funziona solo per questo specifico problema (e quindi si può provare a renderlo più generico), se ci sono dei punti che risultano poco chiari o particolarmente complessi (e provare quindi a semplificarli) e così via.

<h2>STEP 3: Testare l'algoritmo implementato</h2>
Una volta implementato l'algoritmo, non resta che testare il suo funzionamento. Per questo step in particolare, si rimanda alla sezione specifica <a href="https://github.com/LucaBuono/COURSERA-ALGORITHMS-AND-DATA-STRUCTURES-SPECIALIZATION/wiki/Testing-e-stress-testing">Testing e stress testing</a>