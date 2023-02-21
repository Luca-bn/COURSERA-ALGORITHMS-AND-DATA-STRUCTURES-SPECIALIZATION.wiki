Una priority queue è una struttura dati che tiene traccia di un insieme di elementi, ciascuno dei quali ha associata una priorità. Gli elementi con priorità più alta vengono gestiti in modo prioritario, cioè vengono estratti o elaborati prima degli elementi con priorità inferiore.

Un heap è una struttura dati che può essere utilizzata per implementare una priority queue. Un heap è un albero binario completo in cui ogni nodo ha un valore maggiore (o uguale) di qualsiasi valore nei suoi nodi figli. Ci sono due tipi di heap:

<b>Max heap</b>: in un max heap, ogni nodo ha un valore maggiore o uguale a qualsiasi valore nei suoi nodi figli. In altre parole, il nodo radice ha il valore massimo di tutto l'heap.
<b>Min heap</b>: in un min heap, ogni nodo ha un valore minore o uguale a qualsiasi valore nei suoi nodi figli. In altre parole, il nodo radice ha il valore minimo di tutto l'heap.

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

Un heap può essere rappresentato tramite un array, in cui il primo elemento (in posizione 0) è la radice dell'albero, il secondo e il terzo elemento sono i figli del primo nodo, il quarto e il quinto elemento sono i figli del secondo nodo, e così via. Questa rappresentazione garantisce che l'heap sia completo, cioè che tutti i livelli dell'albero siano riempiti con nodi.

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

Per effettuare l'inserimento di un nuovo elemento in un heap, si aggiunge il nuovo elemento alla fine dell'array e si esegue un'operazione chiamata "bubble up" (o "sift up"), in cui il nuovo elemento viene scambiato con il suo genitore finché il nuovo elemento ha una priorità maggiore del suo genitore. Per estrarre l'elemento con la priorità maggiore, si estrae il nodo radice, si sposta l'ultimo elemento dell'array al posto del nodo radice e si esegue un'operazione chiamata "bubble down" (o "sift down"), in cui il nuovo nodo radice viene scambiato con il figlio con priorità maggiore finché il nuovo nodo radice ha una priorità maggiore di entrambi i suoi figli.
