# Progetto Car Emissions

## Autori
Raffaele Biffi - Dario Brusa - Simone Modugno

## Focus Personale
- Preprocessing dei dati
- Alberi Decisionali
- KNN
- Valutazione modelli

## Descrizione
Il progetto analizza il dataset new_cars_price, contenente oltre 32.000 modelli di auto con caratteristiche tecniche e prezzi.  
L'obiettivo è classificare le auto in base al consumo di carburante e identificare le variabili rilevanti per la predizione.

Sono stati esplorati diversi metodi di classificazione:
- Alberi decisionali 
- K-Nearest Neighbors 
- Regressione logistica
- Analisi discriminante quadratica

Il modello migliore risulta essere il **KNN con k=3**, con accuratezza del 95% e AUC 0.9828.

---

## librerie (presenti in requirements.txt)
- **Pacchetti**: `tidyverse`, `caret`, `tree`, `MASS`, `class`, `ISLR`, `ROCR`, `cowplot`, `biotools`, `car`, `naniar`, `mice`, `corrplot`

---

## Dataset
- File: `data/New_cars_price.csv`
- Numero di osservazioni: 32,316
- Numero di variabili selezionate: 15
- Variabile target: `Fuel_Economy` (0 = alto consumo, 1 = basso consumo)

---

## Workflow
1. **Pulizia dati e preprocessing**  
   - Rimozione colonne non necessarie  
   - Ricodifica variabili categoriche  
   - Gestione dei missing values (rimozione e imputazione)

2. **Esplorazione dati e visualizzazioni**  
   - Analisi distribuzioni e boxplot  
   - Calcolo correlazioni

3. **Feature engineering**  
   - trasformazioni logaritmiche
   - Standardizzazione delle variabili numeriche

4. **Modellazione e selezione del modello**  
   - Alberi decisionali con pruning  
   - KNN con selezione ottimale di k  
   - Regressione logistica con stepwise selection  
   - Analisi discriminante quadratica

5. **Valutazione modelli**  
   - Matrici di confusione  
   - Accuracy, sensitivity, specificity  
   - Curva ROC e AUC  

---

## Conclusioni
Il KNN con k=3 si è dimostrato il modello più performante, con ottimi valori di accuratezza e discriminazione tra classi.  
