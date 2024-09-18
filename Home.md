Welcome to the Ripes-RISC-V wiki!

| formel | forklaring | eksempel |
|---|---|---|
| add rd, rs1, rs2 | addisjon verdiene i registre `rs1 + rs2` som lagres i et målregister `rd` | add t0, a0, a1 |
| addi rd, rs1, imm | addisjon mellom verdien i et register `rs1` og en konstant/ummidelbar verdi `imm` som lagres i et målregister `rd` | addi x5, x0, 1 |
| beq rs1, rs2, label | Hvis innholdet i registrene `rs1 & rs2` er like, hopp til etiketten/adressen `label` | beq x5, x6, LeggSammen |
| sub rd, rs1, rs2 | subtraherer verdiene i registre `rs1 - rs2` som lagres i et målregister `rd` | sub x9, x7, x8 |
| jal rd, label | Utfører et hopp til en spesifisert etiketr/adresse `label` og lagrerreturadressen i et register `rd`. `x0` som returadresse betyr at ingen retur lagres | jal x0, Slutt | 
|   |   |   |
|   |   |   |
|   |   |   |
|   |   |   |
