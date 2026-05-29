# Arduino Mega + Laumas W60000 + KS0108 GLCD

Interfaccia industriale per lettura peso tramite protocollo seriale Laumas RS485 e visualizzazione su display grafico KS0108 128x64.

---

# Descrizione

Questo progetto realizza un terminale di visualizzazione peso basato su:

* Arduino Mega 2560
* Indicatore di peso Laumas W60000
* Comunicazione RS485 half-duplex
* Display grafico KS0108 128x64

Il sistema interroga periodicamente l'indicatore Laumas tramite protocollo seriale proprietario, estrae il peso netto e lo visualizza in tempo reale sul display grafico.

---

# Caratteristiche

* Comunicazione RS485 industriale
* Compatibile con protocollo seriale Laumas
* Parsing automatico del peso netto
* Visualizzazione grafica su GLCD KS0108
* Splash screen personalizzato
* Supporto peso positivo/negativo
* Aggiornamento realtime
* Compatibile con Arduino Mega 2560

---

# Hardware utilizzato

## Microcontrollore

* Arduino Mega 2560

## Indicatore di peso

* Laumas W60000

## Interfaccia RS485

Compatibile con:

* MAX485
* SN75176
* equivalenti TTL ↔ RS485

## Display

* KS0108 128x64 Graphic LCD

---

# Collegamenti

## RS485

| Arduino Mega | RS485 Module |
| ------------ | ------------ |
| TX1 (18)     | DI           |
| RX1 (19)     | RO           |
| 22           | RE + DE      |
| GND          | GND          |

---

## KS0108 GLCD

| KS0108  | Arduino Mega |
| ------- | ------------ |
| DI      | A0           |
| RW      | A1           |
| E       | A2           |
| DB0-DB7 | 2-9          |
| CS1     | 10           |
| CS2     | 11           |
| RES     | 12           |

---

# Librerie richieste

Installare:

* Adafruit_GFX
* KS0108_GLCD

---

# Configurazione seriale Laumas

Il progetto utilizza:

* Baudrate: 38400
* Data bits: 8
* Parity: None
* Stop bits: 1

Configurazione Arduino:

```cpp
Serial1.begin(38400, SERIAL_8N1);
```

---

# Protocollo Laumas

## Richiesta peso netto

Comando inviato:

```text
$01n51\r
```

Dove:

| Campo | Significato            |
| ----- | ---------------------- |
| $     | Inizio frame           |
| 01    | Indirizzo dispositivo  |
| n     | Richiesta peso netto   |
| 51    | Checksum XOR ASCII HEX |
| \r    | Fine comando           |

---

# Calcolo checksum XOR

Il checksum viene calcolato eseguendo lo XOR dei caratteri compresi tra `$` escluso e checksum escluso.

Esempio:

```text
0 XOR 1 XOR n = 0x51
```

---

# Esempio risposta Laumas

Possibili frame ricevuti:

```text
N+001234L
```

oppure:

```text
/ST,GS,+0012.34kg
```

Il software estrae automaticamente il valore numerico del peso netto.

---

# Parsing peso

Il sistema:

1. Cerca il campo `N`
2. Estrae le cifre
3. Gestisce il segno negativo
4. Converte il valore in intero
5. Visualizza il peso in kg

Esempio:

```text
N+001234L
```

diventa:

```text
12.34 kg
```

---

# Funzionamento display

Il display KS0108 visualizza:

* splash screen iniziale
* titolo "PESO NETTO"
* valore peso in grande formato
* unità di misura kg

---

# Note importanti

## Evitare uso intensivo di String

Su piattaforme AVR è consigliato utilizzare buffer `char[]` per evitare frammentazione RAM.

## Flickering display

Aggiornare solamente l'area del peso evita sfarfallii sul GLCD.

## Frequenza interrogazione

Una frequenza di 100-200 ms è consigliata per comunicazioni RS485 industriali.

---

# Possibili miglioramenti

* Filtro stabilità peso
* Indicatore NET/GROSS
* Allarmi soglia
* Media mobile
* Watchdog hardware
* Gestione errori protocollo
* Timeout avanzati
* Menu configurazione
* EEPROM configurazione
* RTC timestamp
* Data logger SD
* Ethernet / Modbus TCP

---

# Struttura software

```text
setup()
 ├── init seriali
 ├── init display
 ├── splash screen
 └── avvio sistema

loop()
 ├── richiesta peso
 ├── ricezione RS485
 ├── parsing dati
 └── aggiornamento display
```

---

# Licenza

MIT License

---

# Autore

Davide Di Stasio

2026
