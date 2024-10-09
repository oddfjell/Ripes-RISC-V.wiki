Det som skjedde var at 0x00000037 (55) var lagret i a0 i stedet for 0x0000000a (10)

Hvorfor det skjedde er nok fordi ved bruk av en 5-stage processor w/o forwarding or hazard detection er det mulig å få data hazards. 
Etter addi a1, a1, 3 skal a1 inneholde verdien 10, men ved add a0, a1, a2 har a1 nødvendigvis ikke rukket å oppdatere verdien sin.
Dermed blir a0 = 0x0000002f (47) i stedet.
Observerer videre at feilen skjer nok en gang i sub a0, a3, a0 der verdien ender opp som 0x00000037 (55) i stedet for 10. 
Dette er fordi stykket blir 60 - 5 = 55 som betyr at a0 har i lik grad med a1 ikke fått nok tid til å oppdatere seg selv. 

Grunnen til at verken a0 eller a1 rekker å oppdatere verdien sin er på grunn av de forskjellige 5-stages i prosessoren:
	Instruksjonshenting (IF - Instruction Fetch): Instruksjonen hentes fra minnet.
	Instruksjonsdekoding (ID - Instruction Decode): Instruksjonen dekodes, og de nødvendige registrene leses.
	Utførelse (EX - Execute): Operasjonen (for eksempel addisjon eller subtraksjon) utføres.
	Minneaksess (MEM - Memory Access): Hvis nødvendig, blir data lest fra eller skrevet til minnet.
	Tilbakeskriving (WB - Write Back): Resultatet av instruksjonen skrives tilbake til registerfilen.
    
a0 og a1 var i et sted mellom ID og WB fasen når neste linje begynte i ID fasen og leste av feil verdi siden den lagres i WB fasen. 

Det er mulig å fikse denne feilen ved bruk av NOPs, no-operation-instructions.

```assembly
start:
    li a0, 5
    li a1, 7
    li a2, 40
    li a3, 60
    
    addi a1, a1, 3
    nop
    nop
    add a0, a1, a2
    nop
    nop
    sub a0, a3, a0
```
Fikk 0x0000000a (10) ved bruk av denne koden