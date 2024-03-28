# Pipeline
Una pipeline in PowerShell  consente di concatenare l'output di un comando con l'input di un altro. Questo permette di creare flussi di lavoro complessi e di manipolare i dati in modo efficiente  

Nella pipeline di PowerShell, l'output di un comando viene inviato direttamente all'input del comando successivo tramite un operatore di pipeline (`|`). Ciò significa che il risultato di un comando può essere immediatamente utilizzato come input per un altro comando senza dover salvare l'output in una variabile temporanea

### Esempio

```ps1
Get-ChildItem | Where-Object { $_.Extension -eq ".txt" } | ForEach-Object { $_.FullName }
```  
In questo esempio:
* **`Get-Children`**  elenca tutti i file nella directory corrente  
* **`Where-Object`**  filtra solo i file con estensione ".txt"
* **`ForEach-Object`** elabora ogni file restituendo il percorso completo di ciascun file

## Concetti avanzati
La pipeline può essere utilizzata in modo avanzato con l'operatore `$_`  
Questo simbolo rappresenta l'elemento corrente in elaborazione nella pipeline. Viene spesso utilizzato con cmdlet come ForEach-Object per manipolare singolarmente gli elementi in transito nella pipeline

### Esempio

```ps1
Get-Service | Where-Object { $_.Status -eq "Running" } | Stop-Service
```

In questo esempio:
* **`Get-Service`** estituisce tutti i servizi  
* **`Where-Object`**  filtra solo i servizi in esecuzione
* **`ForEach-Object`** arresta i servizi filtrati