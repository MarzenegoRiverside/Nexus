# NEXUS — Specifica tecnica V1.1

**ONE CORE. MULTIPLE FORMS.**
**NEXUS V1.1** · revisione tecnica (con revisione correttiva) · 1 dicembre 2026 · sostituisce, per la piattaforma hardware, il concept V1.0 del 30 novembre 2026.

Questo documento è il riferimento per i prossimi sviluppi. Design, dimensioni esterne, identità visiva e architettura modulare della V1.0 restano invariati, salvo dove indicato.

## Legenda

| Etichetta | Significato |
|---|---|
| **UFFICIALE** | Dato pubblicato da Raspberry Pi Ltd per il Compute Module 5 |
| **DECISIONE** | Scelta di progetto NEXUS già presa |
| **IPOTESI** | Proposta di progetto da validare su prototipo |
| **DA VERIFICARE** | Dato non confermato o da misurare |
| **APERTO** | Da decidere |

---

## 1. Cosa cambia rispetto alla V1.0

| # | Modifica | Tipo |
|---|---|---|
| 1 | Piattaforma di calcolo: **Raspberry Pi Compute Module 5** al posto del CM4 | DECISIONE |
| 2 | Configurazione proposta: **CM5 Wireless, 8 GB RAM, 64 GB eMMC** | DECISIONE |
| 3 | La mainboard (carrier) va progettata per CM5: nessuna compatibilità automatica con progetti pensati per CM4 | DECISIONE |
| 4 | Interfacce disponibili: si aggiungono 2 × USB 3.0 native; i MIPI diventano 2 × 4 lane configurabili DSI o CSI-2 | UFFICIALE |
| 5 | Consumi, temperature e autonomia con il CM5 non sono noti per NEXUS: vanno misurati sulla configurazione reale | DA VERIFICARE |
| 6 | Ciclo di vita del modulo esteso fino ad almeno gennaio 2036 (il rischio "fine vita CM4 2028" è chiuso) | UFFICIALE |
| 7 | Dimensioni esterne di tutti i moduli: **invariate**. Lo spessore del Core (8,5 mm) diventa un vincolo da verificare | IPOTESI |

Rimangono validi, senza modifiche: impronta comune 76 × 152 mm, NEXUS Link sulla faccia frontale del Core, sistema di aggancio (magneti + perni + ganci + slitta), linguetta strutturale, Keyboard senza batteria, moduli desk, materiali e colori.

---

## 2. Piattaforma di calcolo

### 2.1 Modulo scelto

| Voce | Valore | Stato |
|---|---|---|
| Modulo | Raspberry Pi Compute Module 5 | DECISIONE |
| Variante | Wireless · 8 GB RAM · 64 GB eMMC | DECISIONE |
| Codice d'ordine | CM5108064 (ricavato dallo schema di codifica Raspberry Pi: 1 = wireless, 08 = 8 GB, 064 = 64 GB) | DA VERIFICARE presso il distributore |

### 2.2 Caratteristiche native del CM5 (dati ufficiali)

| Voce | Valore |
|---|---|
| SoC | Broadcom BCM2712, 4 × Arm Cortex-A76 (Armv8) 64 bit, 2,4 GHz |
| RAM | LPDDR4-4267 con ECC (varianti 2 / 4 / 8 / 16 GB) — NEXUS: 8 GB |
| Storage | eMMC (varianti 0 / 16 / 32 / 64 GB) — NEXUS: 64 GB |
| Wireless | Wi-Fi 2,4 / 5 GHz IEEE 802.11 b/g/n/ac, Bluetooth 5.0 / BLE |
| Video | 2 × HDMI 2.0, 4Kp60 |
| MIPI | 2 × transceiver a 4 lane, ciascuno DSI (display) o CSI-2 (camera) |
| USB | 2 × USB 3.0 (5 Gbps, funzionamento simultaneo) + 1 × USB 2.0 |
| PCIe | 1 × PCIe x1 Gen 2 (5 Gbps) |
| Rete | PHY Gigabit Ethernet con IEEE 1588 |
| GPIO | fino a 30, segnali 1,8 V o 3,3 V (fino a 5 UART, 5 I²C, 5 SPI) |
| Multimedia | decoder HEVC 4Kp60 |
| Alimentazione | ingresso singolo +5 V, supporto USB PD fino a 5 A @ 5 V (possibile budget dell'alimentazione del sistema, non consumo costante del modulo) |
| Temperatura di esercizio | −20 °C … +85 °C |
| Formato | 55 × 40 × 4,7 mm, 4 fori M2.5, 2 connettori ad alta densità da 100 pin |
| Ciclo di vita | in produzione fino ad almeno gennaio 2036 |
| Compatibilità con CM4 | meccanicamente compatibile, piedinatura in gran parte compatibile; differenze principali: rimozione delle due interfacce MIPI a 2 lane, aggiunta delle due USB 3.0 |

> Le interfacce sopra sono quelle **del modulo**. Quelle effettivamente disponibili per NEXUS dipendono dalla carrier e dal NEXUS Link (§ 3 e § 8).

---

## 3. Interfacce: dal modulo ai moduli NEXUS

Allocazione proposta delle interfacce native sulla carrier del Core. Nessuna di queste è ancora disponibile: tutte richiedono la progettazione della carrier.

| Interfaccia CM5 | Uso previsto in NEXUS | Dove arriva | Stato |
|---|---|---|---|
| MIPI 0 (4 lane) come DSI | Display del Phone Module | NEXUS Link | IPOTESI · integrità di segnale su pogo pin DA VERIFICARE |
| MIPI 1 (4 lane) come CSI-2 | Fotocamera opzionale del Phone | NEXUS Link | IPOTESI · stesso vincolo |
| USB 2.0 | Hub USB 2.0 sulla carrier → USB-C #2 (Keyboard), periferiche dei moduli | Carrier | IPOTESI |
| USB 3.0 × 2 | Dati veloci verso USB-C #1 e/o verso i moduli desk | USB-C #1 / NEXUS Link | APERTO · USB 3.0 su pogo pin DA VERIFICARE |
| HDMI 2.0 × 2 | Monitor esterni da Desktop Dock e Mini PC | — | APERTO · non instradabili sui 24 contatti attuali |
| PCIe x1 Gen 2 | M.2 NVMe del Mini PC | — | APERTO · stesso vincolo |
| Gigabit Ethernet (PHY) | RJ45 di Dock e Mini PC | — | APERTO · magnetica e connettore lato modulo, coppie MDI sul Link |
| GPIO / I²C / I²S / UART | ID modulo, touch, codec audio, sensore hall della slitta, tasti, LED | Carrier + NEXUS Link | IPOTESI |

Conseguenze della V1.1:
- **Risolto:** in V1.0 USB 3 nei moduli desk richiedeva la PCIe; con il CM5 le USB 3.0 sono native e la PCIe resta libera per l'NVMe del Mini PC.
- **Migliorato:** il display del Phone e la camera opzionale hanno ciascuno un transceiver a 4 lane dedicato.
- **Peggiorato:** ci sono più interfacce ad alta velocità da portare fuori dal Core, e il NEXUS Link ha sempre 24 contatti.

---

## 4. Mainboard (carrier board) del Core

| Requisito | Stato |
|---|---|
| Progettata per CM5: piedinatura, livelli GPIO 1,8 / 3,3 V e alimentazione secondo datasheet CM5. Nessuna carrier precedente è stata realizzata né va considerata compatibile | DECISIONE |
| Due connettori ad alta densità da 100 pin per il modulo; altezza di accoppiamento da scegliere in funzione dello spessore del Core (§ 9) | APERTO |
| Rete 5 V ricavata da una cella Li-Po tramite convertitore; dimensionamento rimandato alle misure di tensioni, correnti e picchi del Proof of Concept | IPOTESI |
| PMIC / caricatore USB-C PD, fuel gauge | APERTO (da progettare) |
| Hub USB 2.0, sensore hall della slitta di blocco, tasti, LED, RTC (il CM5 prevede batteria RTC esterna) | IPOTESI |
| Gestione accensione tramite pulsante (supportata dal CM5) | IPOTESI |
| Codec audio I²S: posizione (Core o Phone Module) | APERTO |
| Antenna Wi-Fi/BT con guscio in alluminio (§ 7) | APERTO |
| Riferimento di progetto: CM5 IO Board (design file pubblici) | DECISIONE |

---

## 5. Energia e batteria

| Voce | Valore | Stato |
|---|---|---|
| Ingresso modulo | +5 V; l'alimentazione supporta USB PD fino a 5 A. È un possibile budget dell'alimentazione del sistema, non il consumo costante del CM5: non va usato per dimensionare cella e convertitori | UFFICIALE (valore) · uso come budget IPOTESI |
| Cella del Core | Li-Po a una cella, ~3.000 mAh, ~11,1 Wh (3.000 mAh × 3,7 V nominali) | IPOTESI V1.0, confermata come punto di partenza |
| Consumo medio e di picco del CM5 nelle configurazioni NEXUS | non misurato | DA VERIFICARE |
| Autonomia | Wh della cella ÷ potenza media misurata; non stimabile senza misure | DA VERIFICARE |
| Keyboard | senza batteria, alimentata dal Core via USB-C | DECISIONE |
| Laptop Module | batteria aggiuntiva + caricatore | APERTO |
| Dock / Mini PC | ingresso USB-C PD; potenza da fornire al Core da definire dopo le misure del Proof of Concept | DA VERIFICARE |

Rivalutazione: il CM5 ha prestazioni superiori al CM4 e il suo assorbimento dipende dal carico. Consumi, temperature e autonomia vanno misurati sulla configurazione reale NEXUS; fino ad allora 11,1 Wh resta un'ipotesi e l'autonomia non è stimabile. Tensioni, correnti e picchi vanno verificati nel Proof of Concept prima di dimensionare cella e convertitori. Mitigazioni candidate, nessuna decisa: profili di potenza nelle configurazioni portatili, cella più grande a parità di impronta (impatta lo spessore), modulo batteria sul retro (già tra gli sviluppi futuri V1.0).

---

## 6. Raffreddamento

| Configurazione | Soluzione | Stato |
|---|---|---|
| Core (Phone, PDA) | Passivo: interfaccia termica + dissipatore in grafite verso il guscio posteriore in alluminio | IPOTESI |
| Desktop Dock | Core a faccia in giù, retro esposto all'aria | IPOTESI · sufficienza DA VERIFICARE con CM5 |
| Mini PC | Ventola nel coperchio | IPOTESI |
| Laptop | Core nell'alloggiamento sul fondo | APERTO |

Rivalutazione: la potenza dissipata dal CM5 dipende dal carico e va misurata nelle configurazioni NEXUS. Il dissipatore ufficiale per CM5 (56 × 41 × 12,7 mm) non entra in un Core da 8,5 mm, quindi nel Core resta solo la dissipazione passiva. Con la Keyboard agganciata sul retro il guscio posteriore è coperto. Va previsto e misurato il throttling sotto carico prolungato.

---

## 7. Connettività

| Voce | Valore | Stato |
|---|---|---|
| Wi-Fi / Bluetooth | 802.11 b/g/n/ac 2,4 / 5 GHz, Bluetooth 5.0 / BLE (CM5 Wireless) | UFFICIALE |
| Antenna | Il CM5 Wireless può usare l'antenna integrata o un'antenna esterna; dentro un guscio in alluminio quella integrata è schermata | APERTO · finestra RF o antenna esterna da progettare |
| Rete cellulare | Non presente: il CM5 non integra un modem. Il Phone V1.1 resta un PDA Wi-Fi/BT | DECISIONE |
| Ethernet | Disponibile solo dove il modulo desk porta RJ45 e magnetica | APERTO |

---

## 8. Display e NEXUS Link

### 8.1 Display

| Modulo | Display | Interfaccia | Stato |
|---|---|---|---|
| Phone | 6″ 18:9, area attiva 68,2 × 136,3 mm, touch | MIPI DSI (fino a 4 lane disponibili sul CM5) + touch I²C | IPOTESI · pannello APERTO |
| Laptop | 11,6″ 16:9, area attiva 256,3 × 144,2 mm | Da definire: DSI, HDMI o bridge | APERTO |
| Dock / Mini PC | Monitor esterni | HDMI 2.0 (dal modulo) | APERTO (instradamento) |

Il pannello 6″ va scelto tra quelli con driver per il CM5; la compatibilità dei pannelli scelti per CM4 non è automatica.

### 8.2 NEXUS Link

| Voce | Valore | Stato |
|---|---|---|
| Posizione | Faccia frontale del Core, bordo inferiore | DECISIONE |
| Contatti | 2 × 12 pad piatti, passo 1,5 mm sul Core; pogo pin sui moduli | IPOTESI |
| Segnali proposti V1.0 | Alimentazione bidirezionale, I²C (ID modulo, touch), USB 2.0, MIPI DSI, I²S, rilevamento presenza | IPOTESI |
| Identificazione moduli | ID via I²C + contatto di presenza | IPOTESI |
| NEXUS Module Protocol (NMP) | Non definito | APERTO |

Rivalutazione: il CM5 rende disponibili più interfacce veloci (2 × USB 3.0, 2 × MIPI a 4 lane, 2 × HDMI, PCIe, GbE) di quante ne possano passare su 24 contatti. Un DSI a 4 lane occupa da solo 10 linee (4 coppie dati + 1 di clock). Opzioni, nessuna decisa:
1. Sottoinsiemi di segnali diversi per famiglia di modulo (portatile / desk) sugli stessi 24 contatti.
2. Connettore aggiuntivo o ad alta densità per i moduli desk.
3. Bridge nei moduli desk (ad esempio dati via USB 3.0).

Per tutte le opzioni va provata l'integrità dei segnali a 5 Gbps (USB 3.0, PCIe) e dei MIPI su pogo pin.

---

## 9. Meccanica e dimensioni (invariate)

| Elemento | Dimensioni (mm) | Stato |
|---|---|---|
| Core | 76 × 152 × 8,5, R8, raccordi 0,6 | IPOTESI · spessore DA VERIFICARE con CM5 |
| Phone Module | 76 × 152 × 5,0 (13,5 con il Core) | IPOTESI |
| Keyboard Module | 152 × 76 × 7,0; 37 tasti, griglia 4 × 10, passo 14,5 | IPOTESI |
| PDA chiuso | 76 × 152 × 20,5 | IPOTESI |
| Laptop | 280 × 190 × 21 (base 15 + coperchio 6) | IPOTESI |
| Desktop Dock | 186 × 104, altezza 14 → 24 | IPOTESI |
| Mini PC | 200 × 120 × 44 | IPOTESI |
| Linguetta | lamina 22 × 112 × 1, cerniera a frizione 0–120°, tipico 68° (schermo a ~16°) | IPOTESI |
| Aggancio | 4 magneti N52 per interfaccia, 2 perni Ø2, 2 ganci, slitta di blocco; Keyboard: magneti + 2 perni | IPOTESI |

Rivalutazione del Core 76 × 152 × 8,5 mm:
- **In pianta: compatibile.** Il CM5 misura 55 × 40 mm, come il CM4, ed entra nell'area mainboard prevista.
- **In spessore: a rischio.** Il modulo è alto 4,7 mm. A questo si sommano l'altezza di accoppiamento dei connettori (da scegliere), la PCB carrier, i gusci (2 × ~0,8 mm) e l'interfaccia termica. Il totale va verificato su un modello CAD con i componenti reali prima di confermare 8,5 mm.
- **Decisione V1.1:** lo spessore resta 8,5 mm come obiettivo. Se la verifica dà un valore superiore, la crescita va assorbita dallo spessore del Core, senza toccare l'impronta 76 × 152.

Materiali e colori invariati: alluminio 6063 CNC sabbiato + anodizzato, linguetta inox o Al 7075, vetro alluminosilicato 0,7 mm, keycap PBT, prototipi in PC/ABS stampati in 3D; Graphite, Anthracite, Satin Silver, accento Deep Green.

---

## 10. Moduli — sintesi V1.1

| Modulo | Funzione | Collegamento | Delta V1.1 |
|---|---|---|---|
| Core | Il computer: CM5, mainboard, cella, energia | NEXUS Link frontale, 2 × USB-C | CM5108064; carrier nuova; spessore e termica da verificare |
| Phone Module | Smartphone/PDA touch 6″, speaker, mic, camera opzionale | NEXUS Link + aggancio | DSI e CSI su transceiver a 4 lane dedicati |
| Keyboard Module | QWERTY meccanica 37 tasti, senza batteria | Cavo USB-C (HID) | Nessuno |
| PDA | Core + Phone + Keyboard | Come sopra; linguetta come supporto | Autonomia da rivalutare |
| Laptop | Display 11,6″, tastiera, touchpad, batteria | Core dal fondo, NEXUS Link | Interfaccia display ancora aperta |
| Desktop Dock | 2 × HDMI, RJ45, 2 × USB-A, USB-C PD | Core a faccia in giù, NEXUS Link | USB 3.0 nativa possibile; potenza verso il Core da definire dopo le misure |
| Mini PC | Scocca chiusa con ventola, M.2 NVMe | Core a faccia in giù, NEXUS Link | PCIe libera per NVMe; termica CM5 |

---

## 11. Software

| Voce | Stato |
|---|---|
| Sistema operativo | APERTO (le schermate nei render V1.0 sono mockup illustrativi) |
| Driver display, touch, audio per CM5 | DA VERIFICARE nella fase di proof of concept |
| NEXUS Module Protocol (NMP) | APERTO, non definito |

---

## 12. Criticità aperte

| # | Elemento | Problema | Conseguenza | Test / approfondimento | Variazione V1.1 |
|---|---|---|---|---|---|
| 1 | NEXUS Link | 24 contatti per DSI 4 lane, CSI, USB 3.0 × 2, HDMI × 2, PCIe, GbE; segnali a 5 Gbps su pogo pin | Moduli desk incompleti o connettore da riprogettare | Scelta tra le opzioni § 8.2; prove di integrità di segnale | Peggiorata |
| 2 | Spessore Core | CM5 4,7 mm + connettori + carrier + gusci + interfaccia termica vs 8,5 mm | Core più spesso o layout da rivedere | Stack-up CAD con componenti reali | Nuova |
| 3 | Termica | Potenza dissipata del CM5 non misurata; solo dissipazione passiva nel Core, retro coperto dalla Keyboard | Throttling, superfici calde | Misure di temperatura su PoC ed EVT | Da rivalutare |
| 4 | Energia | Consumi medi e di picco del CM5108064 non misurati; cella ~11,1 Wh; 5 V / 5 A è solo un budget di alimentazione | Autonomia non stimabile; rischio di cella e convertitore sottodimensionati | Misura di tensioni, correnti e picchi nel PoC, poi scelta cella e convertitore; UN38.3 | Da rivalutare |
| 5 | Carrier board | Da progettare per CM5; nessun progetto CM4 riutilizzabile automaticamente | — | Progetto Mainboard v0 su riferimento CM5 IO Board | Nuova |
| 6 | Display 6″ | Pannello DSI con driver per CM5 non selezionato | Proporzioni e cornici del Phone da rivedere | Selezione pannello e prova su CM5 IO Board | Invariata |
| 7 | Antenna | Guscio in alluminio scherma l'antenna integrata | Ricezione Wi-Fi/BT degradata | Finestra RF o antenna esterna | Invariata |
| 8 | Spessore PDA | 20,5 mm al limite della tascabilità; può crescere con il Core | Configurazione chiave poco portabile | Obiettivo di riduzione | Da rivalutare (dipende da #2) |
| 9 | Switch tastiera | Ingombro 14 × 14,5 mm con passo 14,5 mm: margine nullo | Layout non realizzabile così | Campioni o revisione layout | Invariata |
| 10 | Linguetta | Coppia cerniera, cicli, rigidità lamina 1 mm | Supporto instabile o usura | Prove su prototipo | Invariata |
| 11 | Agganci | Forza magneti, caduta, interferenze con sensori hall | Distacco accidentale | Test di caduta e distacco | Invariata |
| 12 | Audio | Posizione del codec I²S | Audio assente | Decisione Core vs Phone | Invariata |
| 13 | Rete cellulare | CM5 senza modem | Il Phone non telefona | Modulo LTE/5G (sviluppo futuro) | Invariata |
| 14 | Laptop | Interfaccia display 11,6″; gestione di due batterie | Architettura modulo da rivedere | Fase moduli desk | Invariata |
| 15 | Dock / Mini PC | Una sola PCIe Gen 2 x1; uscite HDMI ed Ethernet da instradare | Porte ridotte | Definire instradamento con #1 | Migliorata (USB 3.0 nativa) |
| 16 | Alimentazione desk | Potenza che Dock e Mini PC devono fornire al Core non definita | Instabilità sotto carico | Progetto stadio di alimentazione desk dopo le misure del PoC | Nuova |
| 17 | Industrializzazione | Tolleranze CNC, costi, certificazioni CE / RED | Costi e tempi | Fase DVT | Invariata |

Chiusa rispetto alla V1.0: **ciclo di vita del modulo di calcolo** (CM4 fino ad almeno gennaio 2028 → CM5 fino ad almeno gennaio 2036).

---

## 13. Roadmap aggiornata

| Fase | Contenuto | Gate |
|---|---|---|
| 0 · Concept V1.0 + Revisione V1.1 | Identità, configurazioni, tavola; passaggio a CM5 (questo documento) | Completata |
| 1 · Proof of concept CM5 | CM5108064 su CM5 IO Board + pannello DSI 6″ + Keyboard USB: driver display e touch, audio, **misure di consumo, temperature, tensioni, correnti e picchi** | Software, display e budget energetico validati |
| 2 · Stack-up e prototipo meccanico | CAD con CM5 e connettori reali: conferma o revisione dello spessore Core; gusci stampati in 3D; test magneti, perni, slitta, linguetta | Spessore confermato, aggancio affidabile |
| 3 · Mainboard v0 + NEXUS Link | Carrier per CM5, PMIC, convertitore 5 V dimensionato sulle misure della fase 1, scelta architettura Link, prove di integrità di segnale (MIPI, USB 3.0) | Link funzionante |
| 4 · EVT portatile | Core + Phone + Keyboard completi; prove termiche, autonomia, caduta | PDA utilizzabile |
| 5 · Moduli desk | Desktop Dock → Mini PC → Laptop, con alimentazione verso il Core dimensionata sulle misure | Ecosistema completo |
| 6 · DVT | Gusci CNC in alluminio, costi, certificazioni CE / RED | Pronto per pre-serie |

La roadmap indica la sequenza, non le date.

---

## 14. Documenti e stato dei materiali

| Documento | Stato rispetto alla V1.1 |
|---|---|
| NEXUS_Presentazione_Concept_v1.pdf | V1.0: design valido; le parti su piattaforma hardware (CM4) sono superate da questo documento |
| NEXUS_Tavola_Tecnica_A3.pdf | Valida: le dimensioni non cambiano |
| Render (JPG/PNG) | Validi per forma e design; le diciture "CM4" visibili sui modelli sono superate (stesso formato 55 × 40 mm del CM5) |
| index.html | Aggiornato alla V1.1 |

## 15. Fonti

- Raspberry Pi Compute Module 5 — pagina prodotto: https://www.raspberrypi.com/products/compute-module-5/
- Raspberry Pi Compute Module 5 — product brief: https://pip-assets.raspberrypi.com/categories/944-raspberry-pi-compute-module-5/documents/RP-008181-DS-10-cm5-product-brief.pdf
- Raspberry Pi Compute Module 5 — datasheet: https://datasheets.raspberrypi.com/cm5/cm5-datasheet.pdf
- Raspberry Pi Compute Module 5 IO Board — datasheet: https://datasheets.raspberrypi.com/cm5/cm5io-datasheet.pdf
- Compute Module hardware (documentazione): https://www.raspberrypi.com/documentation/computers/compute-module.html
