Welcome to the Ripes-RISC-V wiki!

| formel | betyr | forklaring | eksempel |
|---|---|---|---|
| add rd, rs1, rs2 | `Add` | Addisjon verdiene i registre `rs1 + rs2` som lagres i et målregister `rd` | add t0, a0, a1 |
| addi rd, rs1, imm | `Add Immediate` | addisjon mellom verdien i et register `rs1` og en konstant/ummidelbar verdi `imm` som lagres i et målregister `rd` | addi x5, x0, 1 |
| sub rd, rs1, rs2 | `Subtract` | subtraherer verdiene i registre `rs1 - rs2` som lagres i et målregister `rd` | sub x9, x7, x8 |
| mv rd, rs | `Move` | Kopierer verdien fra et register `rs` til et annet register `rd` | mv a0, a1 EVT addi rd, rs, 0|
| li rd, imm | `Load Immediate` | Laster en umiddelbar verdi `imm` direkte inn i et register `rd` | li a0, 5 |
|---|---|---|---|
| beq rs1, rs2, label | `Branch if Equal` | Hvis innholdet i registrene er `rs1 = rs2`, hopp til etiketten/adressen `label` | beq x5, x6, LeggSammen |
| bne rs1, rs2, label | `Branch if Not Equal` | Hvis innholdet i registrene er `rs1 != rs2`, hopp til etiketten/adressen `label` | bne x5, x6, LeggSammen |
| blt rs1, rs2, label | `Branch if Less Than` (signed) | Hvis innholdet i registrene er `rs1 < rs2`, hopp til etiketten/adressen `label` | blt x5, x6, LeggSammen |
| bltu rs1, rs2, label | `Branch if Less Than` (unsigned) | Hvis innholdet i registrene er `rs1 < rs2`, hopp til etiketten/adressen `label` | bltu x5, x6, LeggSammen |
| bge rs1, rs2, label | `Branch if Greater Than or Equal` (signed) | Hvis innholdet i registrene er `rs1 >= rs2`, hopp til etiketten/adressen `label` | bge x5, x6, LeggSammen |
| bgeu rs1, rs2, label | `Branch if Greater Than or Equal` (unsigned) | Hvis innholdet i registrene er `rs1 >= rs2`, hopp til etiketten/adressen `label` | bgeu x5, x6, LeggSammen |
|---|---|---|---|
| jal rd, label | `Jump and Link` | Utfører et hopp til en spesifisert etiketr/adresse `label` og lagrerreturadressen i et register `rd`. `x0` som returadresse betyr at ingen retur lagres | jal x0, Slutt | 
| j label | `Jump` | Utfører et hopp til en spesifisert etiketr/adresse `label` | j x0 | 
|---|---|---|---|
| nop  | `No Operation` | no operation | nop EVT addi x0, x0, 0|

Etikette def:<br>
LeggSammen: <br>
&nbsp;&nbsp;&nbsp;&nbsp; add x9, x7, x8 <br>
slt...

