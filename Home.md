il problema di dover ottenere il numero di giorni in un mese

``` go
package main

import(
"github.com/swloopit/golang-gestionedate"
"fmt"
)

func main(){
/*stampa il numero di giorni di aprile = 4  */
fmt.Println(gestionedate.OttieniNumeroDiGiorniInUnMese(2019,4))
}
```

il problema del dover ottenere il giorno della settimana
restituisce un numero compreso tra 0 e 6 
dove 0 rappresenta Domenica
6 rappresenta Sabato
``` go
package main

import(
"github.com/swloopit/golang-gestionedate"
"fmt"
)

func main(){
fmt.Println(gestionedate.OttieniGiorniDellaSettimana(2019,1,12))
}
```
