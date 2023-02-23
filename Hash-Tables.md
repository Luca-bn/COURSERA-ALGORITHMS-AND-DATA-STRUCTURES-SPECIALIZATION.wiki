<h1>Hash tables</h1>
Le hash table (o tabelle hash) sono una struttura dati utilizzata per memorizzare e recuperare dati in modo efficiente. L'idea di base dell'hashing è quella di mappare una chiave (ad esempio una stringa) a un valore (ad esempio un intero) tramite una funzione di hash. La funzione di hash prende in input la chiave e restituisce un valore intero che viene utilizzato come indice nella tabella hash.
<br/><br/>
Le hash table sono particolarmente utili quando si ha la necessità di effettuare operazioni di inserimento, ricerca e cancellazione di elementi in modo veloce. In una hash table, l'accesso a un elemento richiede un tempo di esecuzione costante O(1), a patto che la funzione di hash sia ben scelta e la tabella sia sufficientemente grande.
<br/><br/>
Esistono diverse metodologie per implementare una hash table. Una delle tecniche più comuni è la concatenazione delle collisioni, dove ogni elemento della tabella è una lista concatenata di elementi che hanno la stessa posizione di hash. Quando due o più chiavi hanno lo stesso valore di hash, gli elementi vengono inseriti nella stessa lista.
<br/><br/>
Un'altra tecnica comune è la risoluzione delle collisioni con il metodo dell'indirizzamento aperto. In questo caso, quando due o più chiavi hanno lo stesso valore di hash, si cerca un'altra posizione nella tabella utilizzando una funzione di probing. Esistono diverse funzioni di probing, ad esempio la ricerca lineare, la ricerca quadratica o il double hashing.

<h2>Principali tecniche di hashing</h2>
Uno degli aspetti cruciali quindi durante l'implementazione di una hash table, è la scelta della tecnica di hashing. Di seguito vengono elencate alcune delle principali utilizzate:
<br/><br/>
<ul>
    <li>
        <b>Hashing Divisionale</b>:
        questa tecnica è basata sull'utilizzo del modulo per ottenere l'indice della tabella. In particolare, la
        funzione di
        hash divide la chiave per un numero primo p e restituisce il resto della divisione come indice della tabella. Ad
        esempio, per una tabella di 10 elementi e una chiave "k", la funzione di hash potrebbe essere "h(k) = k % 10".
        Tuttavia, questa tecnica può portare ad una distribuzione non uniforme delle chiavi e quindi ad un alto numero
        di
        collisioni.
        <br/><br/>
        <table>
            <tr>
                <th>Vantaggi</th>
                <th>Svantaggi</th>
            </tr>
            <tr>
                <td>Semplice da implementare</td>
                <td>Può portare ad una distribuzione non uniforme delle chiavi</td>
            </tr>
            <tr>
                <td>Richiede poco spazio per la tabella</td>
                <td>Alto numero di collisioni se le chiavi sono multiple di p o hanno fattori comuni con p</td>
            </tr>
            <tr>
                <td>Buona prestazione in caso di chiavi distribuite uniformemente</td>
                <td></td>
            </tr>
        </table><br/>
    </li>
    <li>
        <b>Hashing Moltiplicativo</b>:
        questa tecnica utilizza una costante "A" compresa tra 0 e 1 e moltiplica la chiave per questa costante.
        Successivamente, viene utilizzata la parte frazionaria del risultato moltiplicativo e viene moltiplicata per la
        dimensione della tabella per ottenere l'indice. Ad esempio, se la dimensione della tabella è 10 e la chiave è
        "k",
        la funzione di hash potrebbe essere "h(k) = floor((A * k) mod 1 * 10)". Questa tecnica ha il vantaggio di
        produrre
        una distribuzione uniforme delle chiavi e di essere efficiente in termini di spazio.
        <br/><br/>
        <table>
            <tr>
                <th>Vantaggi</th>
                <th>Svantaggi</th>
            </tr>
            <tr>
                <td>Produce una distribuzione uniforme delle chiavi</td>
                <td>Richiede un'operazione di punto decimale</td>
            </tr>
            <tr>
                <td>Può essere facilmente adattato alla dimensione della tabella</td>
                <td>Richiede che la costante "A" sia scelta attentamente per evitare cluster</td>
            </tr>
            <tr>
                <td>Buona prestazione in caso di chiavi distribuite uniformemente</td>
                <td></td>
            </tr>
        </table><br/>
    </li>
    <li>
        <b>Hashing a Chiave Perfetta</b>:
        questa tecnica cerca di trovare una funzione di hash che assegni a ogni chiave una posizione unica nella tabella
        senza collisioni. Ad esempio, se la chiave è un intero, la funzione di hash potrebbe essere l'identità (cioè
        "h(k) =
        k"). Tuttavia, questa tecnica richiede di conoscere in anticipo le chiavi che verranno utilizzate e quindi può
        essere difficile da applicare in pratica.
        <br/><br/>
        <table>
            <tr>
                <th>Vantaggi</th>
                <th>Svantaggi</th>
            </tr>
            <tr>
                <td>Non vi sono collisioni, quindi prestazioni ottimali</td>
                <td>Richiede di conoscere in anticipo le chiavi che verranno utilizzate</td>
            </tr>
            <tr>
                <td>Nessun algoritmo di risoluzione delle collisioni necessario</td>
                <td>Richiede spazio aggiuntivo per memorizzare i bit di controllo per ogni posizione della tabella</td>
            </tr>
            <tr>
                <td>Funzionamento efficiente con carico del fattore elevato</td>
                <td></td>
            </tr>
        </table><br/>
    </li>
    <li>
        <b>Hashing Universale</b>:
        questa tecnica utilizza una famiglia di funzioni di hash per ridurre il numero di collisioni. In particolare,
        vengono selezionate casualmente diverse funzioni di hash dalla famiglia e viene scelta una di queste funzioni
        per
        ogni chiave. In questo modo, si garantisce una bassa probabilità di collisione per ogni chiave. Tuttavia, questa
        tecnica richiede una maggiore complessità computazionale per la scelta delle funzioni di hash e per il calcolo
        dell'indice della tabella.
        <br/><br/>
        <table>
            <tr>
                <th>Vantaggi</th>
                <th>Svantaggi</th>
            </tr>
            <tr>
                <td>Bassa probabilità di collisione per ogni chiave</td>
                <td>Maggiore complessità computazionale per la scelta delle funzioni di hash e per il calcolo
                    dell'indice
                    della tabella</td>
            </tr>
            <tr>
                <td>Buona prestazione anche con chiavi distribuite non uniformemente</td>
                <td>Richiede spazio aggiuntivo per memorizzare le funzioni di hash</td>
            </tr>
            <tr>
                <td>Nessuna conoscenza anticipata delle chiavi richiesta</td>
                <td></td>
            </tr>
        </table><br/>
    </li>
</ul>

<h2>Proprietà di una buona funzione di hashing</h2>
<ul>
    <li>
        <b>Uniformità</b>: La funzione di hashing dovrebbe distribuire uniformemente le chiavi nella tabella hash. In altre parole, ogni posizione della tabella dovrebbe avere la stessa probabilità di essere occupata da una chiave.
    </li>
    <li>
        <b>Efficienza</b>: La funzione di hashing dovrebbe essere efficiente e veloce da calcolare. Idealmente, il tempo richiesto per calcolare il valore hash di una chiave dovrebbe essere proporzionale alla lunghezza della chiave stessa.
    </li>
    <li>
        <b>Unicità</b>: La funzione di hashing dovrebbe essere in grado di generare un valore hash unico per ogni chiave. Ciò significa che due chiavi diverse non dovrebbero avere lo stesso valore hash.
    </li>
    <li>
        <b>Robustezza</b>: La funzione di hashing dovrebbe essere robusta contro tentativi di attacco, come ad esempio gli attacchi di collisione. Ciò significa che anche se due chiavi sono molto simili, il loro valore hash dovrebbe essere abbastanza diverso da garantire una distribuzione uniforme nella tabella hash.
    </li>
    <li>
        <b>Adattabilità</b>: La funzione di hashing dovrebbe essere in grado di adattarsi alle variazioni nel set di dati. Ad esempio, se il set di dati viene ampliato, la funzione di hashing dovrebbe essere in grado di gestire l'aumento delle chiavi senza compromettere le prestazioni.
    </li>
    <li>
        <b>Invertibilità</b>: Sebbene non sia sempre necessario, in alcune applicazioni può essere utile che la funzione di hashing sia invertibile, ovvero che sia possibile calcolare la chiave originale partendo dal valore hash. Questo può essere utile, ad esempio, per implementare meccanismi di crittografia.
    </li>
</ul>

<h2>Prorietà di una hash table</h2>
<ul>
    <li>
        <b>Efficienza</b>: La hash table dovrebbe essere efficiente nel tempo e nello spazio. In particolare, le
        operazioni di inserimento, ricerca ed eliminazione dovrebbero richiedere tempi costanti (O(1)) in media.
    </li>
    <li>
        <b>Gestione delle collisioni</b>: La hash table dovrebbe essere in grado di gestire le collisioni in modo
        efficiente. Ciò significa che, in caso di collisione, la tabella dovrebbe essere in grado di trovare rapidamente
        una nuova posizione per la chiave senza compromettere le prestazioni complessive.
    </li>
    <li>
        <b>Adattabilità</b>: La hash table dovrebbe essere in grado di adattarsi alle variazioni nel set di dati. Ad
        esempio, se il set di dati viene ampliato, la hash table dovrebbe essere in grado di gestire l'aumento delle
        chiavi senza compromettere le prestazioni.
    </li>
    <li>
        <b>Fattore di carico controllabile</b>: Il fattore di carico (la percentuale di celle occupate rispetto al
        totale) dovrebbe essere mantenuto a un livello adeguato per garantire prestazioni ottimali. In generale, un
        valore di fattore di carico intorno al 50-70% è considerato una buona scelta.
    </li>
    <li>
        <b>Robustezza</b>: La hash table dovrebbe essere robusta contro tentativi di attacco, come ad esempio gli
        attacchi di collisione. Ciò significa che anche se due chiavi sono molto simili, la tabella dovrebbe essere in
        grado di gestirle correttamente senza compromettere le prestazioni.
    </li>
    <li>
        <b>Struttura dati di supporto</b>: La hash table dovrebbe essere implementata utilizzando una struttura dati di
        supporto efficiente, come ad esempio un array dinamico, una lista concatenata o un albero binario di ricerca
        bilanciato.
    </li>
</ul>

<h2>Load factor e ridimensionamento Hash Table</h2>
Il load factor e il ridimensionamento sono due aspetti importanti di una tabella di hash per garantire una buona efficienza e una gestione adeguata della memoria.
<br/><br/>
Il load factor è il rapporto tra il numero di elementi presenti nella tabella e la dimensione della tabella. In altre parole, il load factor indica quanto "piena" è la tabella. Un load factor troppo elevato può portare a collisioni frequenti e quindi a una diminuzione delle prestazioni dell'algoritmo di hash. In genere, si cerca di mantenere il load factor al di sotto di una soglia prefissata, ad esempio 0.75.
<br/><br/>
Quando il load factor supera la soglia prefissata, si attiva il processo di ridimensionamento della tabella. In genere, la dimensione della tabella viene raddoppiata (o aumentata di una quantità fissa) e tutti gli elementi vengono ricollocati nella nuova tabella in base alla loro nuova posizione calcolata con la nuova funzione di hash. Questo processo di ridimensionamento può richiedere un'allocazione di memoria aggiuntiva e un tempo di esecuzione considerevole, ma è necessario per mantenere le prestazioni dell'algoritmo di hash.
<br/><br/>
La scelta della dimensione iniziale e della soglia del load factor dipende dalle esigenze specifiche dell'applicazione. Una dimensione troppo piccola può causare un aumento delle collisioni, mentre una dimensione troppo grande può comportare uno spreco di memoria. Inoltre, la soglia del load factor deve essere scelta in modo da evitare frequenti ridimensionamenti, ma senza superare il valore massimo accettabile per il load factor. In generale, il processo di scelta della dimensione iniziale e della soglia del load factor è un compromesso tra le prestazioni dell'algoritmo di hash e la gestione efficiente della memoria.

<h2>Esempio di implementazione</h2>
<p>Ecco una possibile implementazione passo-passo di una tabella di hash che supporta l'aggiunta, la
    ricerca, la rimozione degli elementi, nonché la logica del load factor e ridimensionamento.</p>
<ol>
    <li>Definire una classe <code>HashTable</code> che rappresenti la tabella di hash e contenga i seguenti
        attributi:</li>
</ol>
<ul>
    <li><code>table</code>: un array che rappresenta la tabella di hash;</li>
    <li><code>size</code>: la dimensione iniziale della tabella;</li>
    <li><code>count</code>: il numero di elementi presenti nella tabella;</li>
    <li><code>load_factor</code>: la soglia del load factor;</li>
    <li><code>hash_function</code>: la funzione di hash che associa una chiave ad un indice della tabella.</li>
</ul>
<ol start="2">
    <li>
        <p>Definire la funzione di hash <code>hash_function</code> che riceve in input una chiave e restituisce un
            intero rappresentante l'indice della tabella di hash.</p>
    </li>
    <li>
        <p>Implementare il metodo <code>put(key, value)</code> che riceve in input una chiave e un valore e
            inserisce l'elemento nella tabella di hash.</p>
    </li>
</ol>
<ul>
    <li>Verificare se la tabella ha raggiunto il load factor massimo, se sì, effettuare il ridimensionamento.</li>
    <li>Calcolare l'indice della tabella di hash tramite la funzione di hash.</li>
    <li>Gestire le collisioni tramite una delle tecniche di gestione delle collisioni descritte in precedenza.</li>
    <li>Inserire l'elemento nella posizione calcolata e incrementare il contatore di elementi presenti nella
        tabella.</li>
</ul>
<ol start="4">
    <li>Implementare il metodo <code>get(key)</code> che riceve in input una chiave e restituisce il valore
        associato alla chiave, se presente nella tabella di hash.</li>
</ol>
<ul>
    <li>Calcolare l'indice della tabella di hash tramite la funzione di hash.</li>
    <li>Verificare se l'elemento cercato si trova nella posizione calcolata o in una delle posizioni gestite dalle
        tecniche di gestione delle collisioni.</li>
    <li>Restituire il valore associato alla chiave, se presente.</li>
</ul>
<ol start="5">
    <li>Implementare il metodo <code>remove(key)</code> che rimuove l'elemento con la chiave specificata dalla
        tabella di hash.</li>
</ol>
<ul>
    <li>Calcolare l'indice della tabella di hash tramite la funzione di hash.</li>
    <li>Verificare se l'elemento cercato si trova nella posizione calcolata o in una delle posizioni gestite dalle
        tecniche di gestione delle collisioni.</li>
    <li>Rimuovere l'elemento e decrementare il contatore di elementi presenti nella tabella.</li>
</ul>
<ol start="6">
    <li>Implementare la logica del load factor e del ridimensionamento:</li>
</ol>
<ul>
    <li>Verificare se il load factor supera la soglia prefissata.</li>
    <li>In tal caso, raddoppiare la dimensione della tabella (o aumentarla di una quantità fissa).</li>
    <li>Creare una nuova tabella di hash con la nuova dimensione e ri-collocare tutti gli elementi nella nuova
        tabella, calcolando le nuove posizioni tramite la funzione di hash.</li>
    <li>Aggiornare il riferimento alla nuova tabella e ripetere la verifica del load factor ad ogni operazione di
        inserimento.</li>
</ul>

<h2>Pseudocodice</h2>

    # Definizione delle prorpietà utilizzate
    int size; # dimensione della tabella
    int count; # elementi presenti all'interno
    float loadFactor; # percentuale di carico oltre la quale ridimensionare la tabella
    HashFunction<K> hashFunction; # funzione di hashing che restituisce un intero a partire da una chiave
    Entry<K, V>[] table; # array di coppie chiave (K), valore (V)


    # classe rappresentate un'entry della mappa 
    # (ha un puntamento verso l'entry successiva per gestire le collisioni)
    class Entry<K, V>
        K key;
        V value;
        Entry<K, V> next;

    

    # Metodo di inserimento di una nuova coppia chiave valore
    put(K key, V value)
        # Verifica il load factor
        if ((float) count / size > loadFactor)
            resizeTable();
        hash = hashFunction.hash(key);
        index = hash % size; # recupera l'indice in tabella a partire dall'hash
        Entry<K, V> entry = table[index];

        # verifica la catena di entry con lo stesso hash
        while (entry != null)
            # se è già presente questa chiave, aggiorno il valore e ritorno
            if (entry.key == key)
                entry.value = value;
                return;
            entry = entry.next;

        # se non è presente questa chiave, creo una nuova entry alla quale concateno le altre entry con hash uguale
        entry = new Entry<>(key, value, table[index]);
        table[index] = entry;
        count++;


    # metodo per recuperare un valore a partire dalla chiave
    V get(K key)
        int hash = hashFunction.hash(key);
        int index = hash % size;
        Entry<K, V> entry = table[index];
        # cerca tra tutte le entry con lo stesso hash quella che ha la chiave indicata
        while (entry != null)
            if (entry.key == key)
                return entry.value;
            entry = entry.next;
        return null;


    # metodo per la rimozione
    remove(K key)
        int hash = hashFunction.hash(key);
        int index = hash % size;
        Entry<K, V> prev = null;
        Entry<K, V> curr = table[index];
        # cerca tra tutte le entry con lo stesso hash la chiave in input, se la trova, la rimuove e riconnette la catena
        while (curr != null)
            if (curr.key == key)
                if (prev == null)
                    table[index] = curr.next;
                else
                    prev.next = curr.next;
                count--;
                return;
            prev = curr;
            curr = curr.next;


    # metodo per il ridimensionamento della tabella di hash
    resizeTable()
        # in questo esempio, ogni volta raddoppia le dimensioni della tabella
        int newSize = size * 2;
        Entry<K, V>[] newTable = new Entry[newSize];
        
        # inserisce tutte le entry dalla vecchia tabella in quella nuova
        for (Entry<K, V> entry : table)
            while (entry != null)
                int hash = hashFunction.hash(entry.key);
                int index = hash % newSize;
                Entry<K, V> newEntry = newTable[index];
                # le entry vengono reinserite all'indice corrispondente della nuova tabella
                newTable[index] = new Entry<>(entry.key, entry.value, newEntry);
                entry = entry.next;
        
        # aggiorna tabella e dimensioni
        size = newSize;
        table = newTable;
