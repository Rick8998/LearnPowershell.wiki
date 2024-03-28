Una pipeline in PowerShell consente di passare l'output di un comando come input per un altro comando, consentendo di combinare facilmente le operazioni  

`Get-Process | Where-Object { $_.WorkingSet -gt 100MB }`  
In questo esempio, _Get-Process_ restituisce l'elenco dei processi in esecuzione, questo viene passato a _Where-Object_, che filtra i processi il cui set di lavoro è superiore a 100 MB.

