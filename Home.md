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
`