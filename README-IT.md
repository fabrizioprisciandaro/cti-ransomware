# CTI Ransomware — LockBit 3.0

**Caso di studio autonomo bilingue di Cyber Threat Intelligence**

Questo progetto analizza l'ecosistema ransomware LockBit 3.0 utilizzando fonti pubbliche, principalmente l'advisory congiunta CISA/FBI/MS-ISAC AA23-075A del 16 marzo 2023. Comprende modello RaaS, comportamenti riportati, mappatura prudente MITRE ATT&CK, valutazione delle fonti, metodologia di gestione degli indicatori e implicazioni difensive.

## Principi analitici
- Distinguere fatti riportati, giudizi analitici e informazioni non accertate.
- Non presumere che tutti gli affiliati utilizzino la stessa infrastruttura o sequenza TTP.
- Trattare gli IOC storici come osservazioni datate, non come blocklist attive.
- Attribuire soltanto ciò che è supportato dalle fonti citate.

## Contenuti
- `reports/` — report PDF executive e tecnico bilingui.
- `threat-actor/` — profilo LockBit e modello RaaS.
- `campaign-analysis/` — perimetro e narrazione analitica.
- `iocs/` — struttura del registro IOC e relative cautele.
- `mitre-attack/` — mappatura prudente dei comportamenti.
- `source-intelligence/` — registro e valutazione delle fonti.
- `assessments/` — giudizi chiave e lacune informative.
- `references/` — metodologia e bibliografia.
- `data/` — giudizi analitici strutturati.

## Dichiarazione di integrità
Progetto didattico documentale basato su fonti pubbliche. Non è un'attività di threat hunting live, un'indagine reale, esperienza lavorativa o accesso a intelligence non pubblica. Non include malware o codice malevolo. Il CSV IOC contiene esclusivamente un esempio sintetico di struttura, non un IOC LockBit.
