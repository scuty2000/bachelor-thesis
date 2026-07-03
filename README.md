# Knowledge Distillation e Fine-Tuning di LLM per la Chimica Prebiotica

Questo repository contiene il codice sorgente LaTeX della Tesi di Laurea Triennale in Informatica (L-31) sviluppata presso la Sapienza Università di Roma. L'elaborato è stato formattato utilizzando la classe LaTeX `Sapthesis`.

* **Autore:** Luca Scutigliani


* **Relatrice:** Prof.ssa Tiziana Castrignanò


* **Anno Accademico:** 2025/2026



---

## 📖 Sommario del Progetto

L'estrazione automatizzata di complessi network relazionali dalla letteratura scientifica non strutturata rappresenta una sfida aperta nell'ambito dell'Information Extraction. Questo progetto presenta la progettazione e lo sviluppo di un'architettura software end-to-end, denominata PreBioChem-Fetch, volta ad automatizzare l'estrazione di reazioni di chimica prebiotica.

Il sistema supera le limitazioni dei classici strumenti basati su regole o su Named Entity Recognition (NER) applicando il paradigma della Knowledge Distillation ai Large Language Models (LLM).

---

## ⚙️ Architettura e Pipeline

Il lavoro si articola in una pipeline di acquisizione ed elaborazione dati in più fasi:

* **Raccolta e Normalizzazione:** Costruzione di un corpus di pubblicazioni scientifiche in formato Markdown tramite l'interrogazione delle API di OpenAlex e tecniche di web scraping.


* **Generazione del Dataset Sintetico (Teacher Model):** Impiego del modello LLM di grandi dimensioni Qwen3.5-397B-A17B, sfruttando l'infrastruttura HPC del supercomputer Leonardo (CINECA).


* **Supervised Fine-Tuning (Student Model):** Addestramento di un modello più compatto (Qwen3-4B-Thinking) ottimizzato tramite il metodo parameter-efficient RS-LORA, riuscendo a preservare un'ampia finestra di contesto da 128.000 token.


* **Piattaforma PreBioChem-DB:** Sviluppo di una piattaforma full-stack formata da un database relazionale (SQLite) ed una interfaccia web (Vue.js e Go) basata sul paradigma Human-In-The-Loop (HITL) per la validazione manuale da parte di esperti.



---

## 📊 Metodologia di Valutazione

Per valutare oggettivamente le reali capacità di astrazione chimica del modello ed aggirare le rigidità delle metriche NLP standard, è stata formalizzata una metrica algoritmica multi-livello.

Ad esempio, al **Livello I** (Normalizzazione delle Entità), la capacità del modello di identificare le entità chimiche è valutata calcolando l'Entity F1-Score:

$$F1_{ent}=2\cdot\frac{Precision_{ent}\cdot Recall_{ent}}{Precision_{ent}+Recall_{ent}}$$

I livelli successivi si avvalgono dell'Algoritmo Ungherese per l'allineamento strutturale delle reazioni e dell'analisi dei pathway reattivi modellati come Grafi Aciclici Orientati (DAG) per valutarne la topologia.

---

## 🏆 Risultati Sperimentali

I risultati sperimentali dimostrano la solidità dell'architettura e definiscono la prima solida baseline quantitativa per la strutturazione della letteratura nella chimica prebiotica. Il modello Student ha registrato i seguenti punteggi post-addestramento:

| Metrica di Valutazione | Punteggio (PreBioChem-4B) |
| --- | --- |
| **Entity F1-Score** (Livello I) | 0.719

 |
| **Strict Score Strutturale** (Livello II) | 0.438

 |
| **Network F1-Score** (Livello III) | 0.513

 |
