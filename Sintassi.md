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