# Mistipè — Piano d'azione: crosswalk verso CIDOC-CRM / Linked Art

*Obiettivo: mappare le sei entità del modello dati su uno standard semantico riconosciuto dalla comunità Heritage Science.*

## Panoramica

| Fase | Settimana | Output atteso |
|---|---|---|
| 1. Preparazione | Settimana 1 | Versione dello standard dichiarata per iscritto; foglio di lavoro aperto con tutti i campi elencati |
| 2. Prima mappatura | Settimana 2 | Tabella di corrispondenza entità → classe CRM, completa per le sei entità |
| 3. Casi difficili | Settimana 3 | Tabella dei casi difficili con decisione motivata per ciascun campo |
| 4. Validazione | Settimana 4 | 3-5 record di esempio in JSON-LD, verificati manualmente |
| 5. Prototipo tecnico (facoltativa) | Settimana 5 | Script funzionante + file di export per il dataset pilota |
| 6. Scrittura | Dopo la validazione | Sezione di tesi con tabella di crosswalk e discussione dei gap dello standard |

## 1. Preparazione (Settimana 1)

**Attività**

Scegliere lo standard (consigliato: Linked Art, basato su CIDOC-CRM) e fissare la versione (Linked Art 1.0 / CIDOC-CRM 7.1.3). Aprire un foglio di lavoro con una riga per ogni campo delle sei entità, non solo per ogni entità.

**Output atteso**

Versione dello standard dichiarata per iscritto; foglio di lavoro aperto con tutti i campi elencati.

**Note**

Dichiarare la versione evita ambiguità quando lo standard verrà aggiornato.

## 2. Prima mappatura (Settimana 2)

**Attività**

Mappare ogni entità sulla classe CIDOC-CRM corrispondente (vedi foglio 'Crosswalk entità'). Lavoro di tavolino, non di codice.

**Output atteso**

Tabella di corrispondenza entità → classe CRM, completa per le sei entità.

**Note**

Partire dalla tabella già abbozzata nel foglio 2 e correggerla/completarla.

## 3. Casi difficili (Settimana 3)

**Attività**

Analizzare i campi che non hanno un corrispettivo diretto in CRM (`certainty_level`, `presence_type`, `rights_status`). Decidere per ciascuno: estensione via P3 has note, pattern E13 Attribute Assignment, o dichiarazione esplicita di non-mappatura.

**Output atteso**

Tabella dei casi difficili con decisione motivata per ciascun campo (vedi foglio 'Casi difficili').

**Note**

Dichiarare onestamente cosa NON mappa è metodologicamente forte quanto mappare: è materiale per la tesi.

## 4. Validazione (Settimana 4)

**Attività**

Tradurre a mano 3-5 record reali del dataset pilota (es. Modone 1486) in JSON-LD secondo lo schema Linked Art.

**Output atteso**

3-5 record di esempio in JSON-LD, verificati manualmente.

**Note**

Se un record non si lascia tradurre facilmente, la mappatura di quella riga va rivista.

## 5. Prototipo tecnico — facoltativa (Settimana 5)

**Attività**

Scrivere uno script Python minimo che genera l'export JSON-LD Linked Art dalle 20 città del dataset pilota.

**Output atteso**

Script funzionante + file di export per il dataset pilota.

**Note**

Non necessaria per la tesi, ma utile come dimostrazione in una presentazione o conferenza.

## 6. Scrittura (Dopo la validazione)

**Attività**

Scrivere la sezione di metodo della tesi che documenta il crosswalk, inclusi i casi che non hanno mappato e perché.

**Output atteso**

Sezione di tesi con tabella di crosswalk e discussione dei gap dello standard.

**Note**

Il punto in cui CIDOC-CRM non copre il consenso revocabile di una persona vivente è il contributo originale, non una lacuna da nascondere.
