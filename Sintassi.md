## General
###  Comandi
In PowerShell, i comandi seguono uno schema di denominazione _Verb-Noun_. Il verbo specifica l'azione da compiere, mentre il sostantivo specifica l'oggetto su cui compiere l'azione. Ad esempio, _Get-Process_ è un comando che restituisce l'elenco dei processi in esecuzione

### Variabili
Le variabili iniziano con il simbolo del dollaro ($)  
Si può assegnare un valore a una variabile utilizzando l'operatore di assegnazione (=)  
```ps1
$nomeVariabile = "valore"
```

### Array
Gli array sono raccolte ordinate di oggetti  
Si possono definire utilizzando la sintassi @()  
```ps1
$myArray = @(1, 2, 3, 4, 5)
```


### Commenti
I commenti in PowerShell iniziano con il simbolo #. I commenti possono essere su una linea o multi-linea  
```ps1
# Questo è un commento su una linea
```   

```ps1
<#  
Questo è un commento
multi-linea 
#>
```

## Operatori logici e di confronto
### Operatori di confronto
Gli operatori di confronto vengono utilizzati per confrontare due valori e restituiscono un valore booleano (vero o falso) in base al risultato del confronto  

`-eq` Verifica se due valori sono uguali  
`-ne` Verifica se due valori non sono uguali  
`-gt` Verifica se un valore è maggiore di un altro  
`-lt` Verifica se un valore è minore di un altro  
`-ge` Verifica se un valore è maggiore o uguale a un altro  
`-le` Verifica se un valore è minore o uguale a un altro  

### Operatori logici
`-and` Restituisce vero se entrambe le condizioni sono vere  
`-or` Restituisce vero se almeno una delle condizioni è vera  
`-not` Inverte il risultato di una condizione booleana

### Esempio
```ps1
# Verifica se $numero è maggiore di 5 e minore di 10
if ($numero -gt 5 -and $numero -lt 10) {
    Write-Output "Il numero è compreso tra 5 e 10"
}

# Verifica se $valore è uguale a "A" o "B"
if ($valore -eq "A" -or $valore -eq "B") {
    Write-Output "Il valore è A o B"
}

# Verifica se $condizione è falsa
if (-not $condizione) {
    Write-Output "La condizione è falsa"
}
```  

## Cicli e condizioni
### for
```ps1
for ($i = 1; $i -le 5; $i++) {
    Write-Output $i
}
```

### foreach
```ps1
$numbers = @(1, 2, 3, 4, 5)
foreach ($number in $numbers) {
    Write-Output $number
}

```

### if
```ps1
$numero = 10
if ($numero -gt 5) {
    Write-Output "Il numero è maggiore di 5"
}

```

### if-else
```ps1
$numero = 3
if ($numero -gt 5) {
    Write-Output "Il numero è maggiore di 5"
} else {
    Write-Output "Il numero non è maggiore di 5"
}
```

### while
```ps1
$counter = 1
while ($counter -le 5) {
    Write-Output $counter
    $counter++
}
```

### do-while
```ps1
$array = @("item1", "item2", "item3")
$counter = 0;

do {
   $array[$counter]
   $counter += 1
} while($counter -lt $array.length)
```