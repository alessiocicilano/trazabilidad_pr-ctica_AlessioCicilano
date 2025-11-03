# Trazabilidad Práctica - Sessione 1

**Autore:** Alessio Cicilano  
**Data:** 3 Novembre 2025  
**Versione Python:** 3.12.12

---

## 📋 Descrizione

Questo progetto implementa un sistema di tracciabilità per notebook Jupyter, garantendo la riproducibilità e l'integrità dei dati attraverso l'uso di hash crittografici e registri immutabili.

## 🎯 Obiettivi

- **Puesta a punto**: Configurazione dell'ambiente di lavoro e registrazione dei dati di base
- **Trazabilidad**: Implementazione di un sistema di tracciabilità tramite hash SHA-256
- **Reproducibilidad**: Creazione di una struttura standardizzata per analisi riproducibili
- **Verificabilidad**: Sistema di verifica dell'integrità dei file

## 🛠️ Funzionalità

### 1. Registrazione Ambiente
- Timestamp di inizializzazione
- Versione Python utilizzata
- Identificazione utente di sistema

### 2. Struttura Standardizzata
Il notebook segue una struttura a 4 sezioni:
- **DATOS**: Descrizione e caricamento dei dati
- **MÉTODO**: Metodologia applicata
- **MÉTRICAS**: Metriche e risultati
- **DISCUSIÓN**: Analisi e conclusioni

### 3. Sistema di Integrità
- Calcolo dell'hash SHA-256 del notebook
- Creazione di registro JSON (WORM logic)
- Verifica dell'integrità del file

### 4. Autovalutazione EEE
Sistema di valutazione su tre criteri:
- **Exactitud** (Precisione)
- **Explicabilidad** (Spiegabilità)
- **Economía** (Efficienza)

## 📦 Dipendenze

```python
- datetime
- platform
- getpass
- hashlib
- os
- json
```

(Tutte librerie standard di Python, nessuna installazione aggiuntiva richiesta)

## 🚀 Utilizzo

1. Apri il notebook `trazabilidad_práctica_AlessioCicilano.ipynb`
2. Esegui le celle in sequenza
3. Il sistema genererà automaticamente:
   - Log di inizializzazione
   - Hash SHA-256 del file
   - File `registro_hash.json` con i metadati
4. Verifica l'integrità eseguendo l'ultima cella

## 📝 Output Generati

- **registro_hash.json**: Contiene hash, nome file e timestamp
- **Console output**: Informazioni di sistema e verifiche di integrità

## ✅ Verifica Integrità

Il notebook include un sistema di auto-verifica che:
1. Calcola l'hash originale del file
2. Ricalcola l'hash corrente
3. Confronta i due valori per rilevare modifiche

Risultato: ✅ Hash coincidenti - Integrità verificata

## 📊 Risultati Autovalutazione

| Criterio | Punteggio |
|----------|-----------|
| Exactitud | 2/2 |
| Explicabilidad | 2/2 |
| Economía | 2/2 |

**Commento**: Plantilla y hash verificados correctamente

## 🔐 Sicurezza

Il sistema implementa:
- **Hash crittografici** SHA-256 per garantire l'integrità
- **WORM logic** (Write Once, Read Many) per i registri
- **Timestamp** ISO 8601 per tracciabilità temporale

## 📚 Struttura del Progetto

```
.
├── trazabilidad_práctica_AlessioCicilano.ipynb  # Notebook principale
├── registro_hash.json                           # Registro di integrità
└── README.md                                    # Questo file
```

## 🤝 Contributi

Progetto didattico per il corso di Data Science - Sessione 1

## 📄 Licenza

Progetto educativo - Alessio Cicilano © 2025

