<h1>Disjoined Sets</h1>
I disjoined sets sono una struttura dati utilizzata per gestire collezioni di insiemi disgiunti. L'obiettivo di questa struttura dati è quello di supportare due operazioni principali: unione e ricerca del set di appartenenza di un elemento.
<br/><br/>
La struttura dati dei disjoined sets può essere implementata utilizzando una struttura ad albero. In particolare, ogni insieme è rappresentato da un albero, dove ogni nodo rappresenta un elemento dell'insieme e il padre di un nodo rappresenta il rappresentante dell'insieme. Inizialmente, ogni nodo viene creato come radice di un albero, ovvero come un insieme singleton.

<h2>possibili operazioni</h2>
<table>
    <thead>
        <tr>
            <th><b>Operazione</b></th>
            <th><b>Descrizione</b></th>
            <th><b>Runtime</b></th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td><b>MakeSet(x)</b></td>
            <td>Crea un nuovo set contenente l'elemento x</td>
            <td>O(1)</td>
        </tr>
        <tr>
            <td><b>Union(x, y)</b></td>
            <td>Unisce i due set contenenti gli elementi x e y</td>
            <td>O(log n)</td>
        </tr>
        <tr>
            <td><b>Find(x)</b></td>
            <td>Restituisce il rappresentante del set che contiene l'elemento x</td>
            <td>O(log n)</td>
        </tr>
    </tbody>
</table>

dove n rappresenta il numero totale di elementi nella collezione di set.

L'operazione MakeSet è l'operazione più semplice e richiede solo la creazione di un nuovo set contenente l'elemento specificato. <br/>
L'operazione Union unisce due set distinti in un unico set. Il tempo di esecuzione dell'operazione Union dipende dalla dimensione degli alberi degli insiemi coinvolti nell'unione e può essere ridotto utilizzando la tecnica dell'<b>unione per rango</b>. <br/>
Infine, l'operazione Find cerca il rappresentante del set che contiene l'elemento specificato e utilizza la tecnica della compressione del percorso per migliorare l'efficienza. Il tempo di esecuzione dell'operazione Find dipende anche dalla dimensione dell'albero dell'insieme e può essere ridotto utilizzando la tecnica della <b>compressione del percorso</b>.
<br/><br/>

<h2>Ottimizzazione del percorso ed unione per rango</h2>
L'unione per rango e la compressione del percorso sono due tecniche importanti che possono essere utilizzate per migliorare l'efficienza delle operazioni sui disjoined sets basati su strutture ad albero.
<br/><br/>
L'<b>unione per rango</b> è una tecnica che permette di unire due alberi con altezza minore a un albero con altezza maggiore, riducendo così l'altezza complessiva dell'albero risultante. In particolare, quando viene effettuata l'unione di due insiemi, si sceglie il rappresentante dell'albero con rango minore (ovvero l'altezza dell'albero), e si collega il padre del rappresentante dell'altro insieme a questo rappresentante. In questo modo, l'altezza dell'albero risultante è limitata dalla somma dei ranghi degli alberi originari, e l'efficienza dell'operazione di ricerca del rappresentante migliora.
<br/><br/>
La <b>compressione del percorso</b> è una tecnica che consente di ridurre la profondità dell'albero attraversato durante l'operazione Find. In particolare, durante la ricerca del rappresentante di un elemento all'interno di un albero, si modifica il padre di ogni nodo visitato in modo che punti direttamente al rappresentante stesso. In questo modo, tutti i nodi visitati durante la ricerca vengono collegati direttamente al rappresentante, riducendo la profondità dell'albero e migliorando l'efficienza delle future ricerche.

<h2>Implementazione</h2>
<ol>
<li>
<b>Inizializzazione</b>: Creare un array "parent" di dimensione "n" e inizializzarlo in modo che ogni elemento sia il proprio genitore. Inizializzare un array "rank" di dimensione "n" e inizializzarlo con tutti gli elementi a 0.
</li>
<li>
<b>Ricerca</b>: Per trovare il rappresentante di un elemento "x", utilizzare la tecnica della compressione del percorso. Scorrere l'albero dei genitori partendo da "x" e assegnare ogni elemento incontrato durante lo scorrimento del percorso direttamente al rappresentante trovato. In questo modo, si riduce la profondità dell'albero e si velocizza la successiva ricerca del rappresentante.
</li>
<li>
<b>Unione</b>: Per unire due insiemi contenenti gli elementi "x" e "y", trovare i rispettivi rappresentanti utilizzando la tecnica della compressione del percorso. Se i due rappresentanti sono gli stessi, i due insiemi sono già stati uniti e non è necessario fare altro. Altrimenti, unire i due insiemi utilizzando la tecnica dell'unione per rango. In particolare, collegare il rappresentante dell'insieme con rango minore al rappresentante dell'altro insieme. Se i due rappresentanti hanno lo stesso rango, scegliere uno degli insiemi come radice e aumentare il suo rango di uno.
</li>
<li>
<b>Ricerca per rango</b>: Mantenere un array "rank" per tenere traccia del rango di ogni albero. Durante l'unione di due insiemi, confrontare il loro rango e unire il sottoalbero con rango minore al sottoalbero con rango maggiore. In questo modo, si riduce la profondità dell'albero e si velocizzano le future operazioni.
</li>
<li>
<b>Compressione del percorso</b>: Durante la ricerca del rappresentante di un elemento, applicare la tecnica della compressione del percorso. Ogni volta che si attraversa un elemento durante la ricerca, assegnarlo direttamente al rappresentante trovato. In questo modo, si riduce la profondità dell'albero e si velocizzano le future operazioni.
</li>
</ol>

<h2>Pseudocodice</h2>

    class DisjointSets: # classe che implementa la struttura dati
       array parent[n]
       array rank[n]
    
    DisjointSets(n): # metodo che inizializza la classe
        for i from 0 to n-1:
            parent[i] = i
            rank[i] = 0

    find(x):
        if parent[x] != x:
            parent[x] = find(parent[x]) # compressione del percorso
        return parent[x]
        
    union(x, y):
        x_root = find(x)
        y_root = find(y)
        if x_root == y_root:
            return
        if rank[x_root] < rank[y_root]:
            parent[x_root] = y_root
        else if rank[x_root] > rank[y_root]:
            parent[y_root] = x_root
        else:
            parent[y_root] = x_root
            rank[x_root] = rank[x_root] + 1 # unione per rango
