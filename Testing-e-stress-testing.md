<h1>Come testare un algoritmo</h1>
Di seguito vengono elencate alcune delle principali metodologie di testing:
<ol>
<li>
<b>Unit testing:</b> Questa tipologia di test consiste nel testare i singoli componenti dell'algoritmo al fine di verificare che ognuno di questi funzioni in modo corretto. <br/>
Questi tipi di test sono molto importanti in quanto aiutano ad individuare immediatamente il punto in cui l'algoritmo può avere problemi, evitando così di sprecare molto tempo in fase di debug.<br/>
Per fare un esempio, si può ipotizzare un algoritmo che in un certo step al suo interno, richiama un metodo in modo ricorsivo. Fare unit test su quel singolo metodo, può rivelare eventuali problemi (come ad esempio problemi di stackoverflow) che quindi possono essere risolti passando ad un'implementazione di tipo iterativo.
</li>
<li>
<b>Integration testing:</b> Questa tipologia di test consiste nel testare l'intero algoritmo, con ognuno dei componenti o sistemi che interagiscono con quest'ultimo. Lo scopo in questa particolare tipologia di test è assicurarsi che il singolo algoritmo funzioni in modo corretto (e coerente) con il resto del programma (o programmi) di cui fa parte.
</li>
<li>
<b>Functional testing:</b> Qui l'algoritmo viene testato utilizzando una serie di input ed output ben definiti, al fine di assicurarsi il suo corretto funzionamento.<br/>
In questo caso quindi, bisogna realizzare degli input ad hoc e calcolare manualmente l'output (o gli output) che l'algoritmo deve restituire. In questa tipologia di test è bene verificare casi particolari come ad esempio i "corner cases".
</li>
<li>
<b>Performance testing:</b> In questo caso vengono testati il runtime e le risorse utilizzate dall'algoritmo al fine di assicurarsi che questo sia efficiente e scali bene all'aumentare delle dimensioni dell'input.
</li>
<li>
<b>Stress testing:</b> Qui viene testato il comportamento dell'algoritmo sotto condizioni estreme e casi limite e serve ad assicurarsi che l'algoritmo non si rompa o si comporti in modo anomalo.
</li>
<li>
<b>User acceptance testing:</b> In questo caso l'algoritmo viene testato con utenti reali al fine di assicurarsi che rispecchi gli effettivi bisogni e funzionalità.
</li>
<li>
<b>A/B testing:</b> L'algoritmo viene testato con una sua versione (o implementazione) differente, al fine di verificare quale di queste abbia performance migliori.
</li>
</ol>

<h2>Stress testing</h2>
Qui entriamo leggermente più nel dettaglio di come effettuare stress test su un algoritmo, in quanto questa tipologia di test potrebbe rivelarsi una delle più utili tra quelle elencate.<br/>
<b>NB:</b> ovviamente questo non significa ignorare le altre tipologie di test!<br/><br/>
Un buon modo per effettuare stress test è quello di implementare una versione "nativa" dell'algoritmo (per nativa si intende una versione non particolarmente elaborata o efficiente) che funzioni in modo corretto (produca l'output corretto dato un certo input) e confrontare (a parità di input) l'output fornito dall'algoritmo con quello ottenuto dalla sua versione nativa.<br/></br>
In questo caso quindi, è opportuno andare a generare gli input in modo randomico, passarli all'algoritmo nativo, poi a all'algoritmo implementato e verificare che gli output coincidano.<br/>
Questo può essere fatto ad esempio inserendo l'intera logica all'interno di un while loop che si ferma solo quando gli output sono differenti ed in questo caso, salvi gli input utilizzati in modo da poter essere poi testati / debuggati singolarmente.
<br/>
<br/>
Volendo fare un esempio, ipotizziamo di aver implementato un algoritmo come il binary search, il quale ricerca un elemento all'interno di un array ordinato in O(logN), che richiede in input un array ordinato di elementi e l'elemento da trovare e restituisce in output l'elemento trovato o NULL in caso questo non sia presente.<br/>
Per effettuare degli stress test in questo caso, implementiamo una sua versione nativa (come il linear search) il quale richiede O(N) come runtime per trovare l'elemento in oggetto, che utilizzi gli stessi input del binary search e restituisca lo stesso output.<br/>
Costruiamo quindi la logica di creazione dell'input (array ed elemento da cercare), passiamo gli input prima ad un algoritmo e successivamente all'altro ed infine confrontiamo i 2 output, il tutto all'interno di un while loop. Ottenendo così un risultato simile:<br/>
<code>while(true):
   Item[] items = createRandomItems();
   Item toFind = getRandomItem();
   if(naive(items, toFind) != binarySearch(items, item))
      print(items, toFind);
      break;</code>