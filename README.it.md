<div align="center">

# Benchmark per numeri grandi: int di Python vs gmpy2 (mpz, xmpz)

[![English Version](https://img.shields.io/badge/README-English-blue?style=flat-square)](README.md)

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square&logo=python&logoColor=white)

</div>

## Panoramica

Questo archivio contiene un benchmark prestazionale completo che confronta gli interi a precisione arbitraria nativi di Python (`int`) con la libreria GNU Multiple Precision Arithmetic (GMP), interfacciata tramite il modulo `gmpy2`.

L'obiettivo è stabilire con precisione quando e come utilizzare `gmpy2` in computazioni matematiche su larga scala, valutando nello specifico le differenze tra:
1.  **Python int**: Nativo, immutabile.
2.  **gmpy2 mpz**: Ottimizzato in C, immutabile.
3.  **gmpy2 xmpz**: Ottimizzato in C, mutabile (permette la modifica della memoria in-place).

## Metodologia

Ogni punto dati si basa su 10.000 campioni e i valori riportati sotto sono mediane. Le singole moltiplicazioni (Test 1) sono troppo brevi per essere cronometrate una alla volta, quindi ogni campione misura un blocco di ripetizioni con `timeit` e divide per il loro numero. I Test 2 e 3 cronometrano con `time.perf_counter()` dei cicli dentro funzioni, eseguendo i tre tipi in ordine casuale. Le distribuzioni sono mostrate con la stima della densità di kernel (KDE).

I risultati sono stati misurati su una macchina virtuale Linux condivisa in cloud (Python 3.13, gmpy2 2.3.2). La macchina alternava uno stato più veloce e uno più lento, perciò le curve dei Test 2 e 3 hanno più di un picco. Su altri computer i tempi assoluti saranno diversi.

## Risultati

### 1. Punto di Incrocio su Singola Operazione
Verifica il tempo di esecuzione della moltiplicazione di due numeri con un numero di cifre crescente (da 10 a 100.000 cifre).

![Test 1: Crossover Point](./results/test_1.png)

| Cifre | Python int | gmpy2 mpz | int / mpz |
|---:|---:|---:|---:|
| 10 | 49 ns | 45 ns | 1,1x |
| 30 | 37 ns | 30 ns | 1,2x |
| 100 | 182 ns | 84 ns | 2,2x |
| 300 | 1,09 µs | 289 ns | 3,8x |
| 1.000 | 9,23 µs | 1,62 µs | 5,7x |
| 3.000 | 40,5 µs | 6,98 µs | 5,8x |
| 10.000 | 435 µs | 58,5 µs | 7,4x |
| 100.000 | 13,4 ms | 1,16 ms | 11,6x |

**Conclusione:** Con gli operandi già convertiti, la moltiplicazione `mpz` qui non è mai risultata più lenta di quella `int`. La differenza è piccola fino a qualche decina di cifre e cresce con la dimensione. Il costo della conversione tra `int` e `mpz` non è misurato.

### 2. Accumulo e Stress della Memoria
Verifica un ciclo `for` standard che esegue 500.000 addizioni semplici (`+= 1`) partendo da zero.

![Test 2: Memory Stress Test](./results/test_2.png)

Mediane: `int` 11,9 ms, `xmpz` 14,3 ms, `mpz` 19,9 ms.

**Conclusione:** Per cicli semplici su valori piccoli, `int` nativo è il più veloce. Tra i tipi GMP, il mutabile `xmpz` è circa 1,4 volte più veloce di `mpz` perché non crea un nuovo oggetto a ogni passo. Il costo del ciclo è incluso in tutti e tre i tempi.

### 3. Scalabilità Algoritmica (Fattoriale Iterativo)
Verifica il calcolo di 20000! attraverso un ciclo di moltiplicazione iterativo, in cui il numero diventa grande ma a ogni passo viene moltiplicato per un intero piccolo.

![Test 3: Iterative Factorial](./results/test_3.png)

Mediane: `xmpz` 27,9 ms, `mpz` 30,3 ms, `int` 75,2 ms.

**Conclusione:** Entrambi i tipi GMP sono circa 2,5-2,7 volte più veloci di `int`. `xmpz` è solo circa l'8% più veloce di `mpz`. Questo test moltiplica un numero grande per uno piccolo, quindi non dice nulla sugli algoritmi di GMP per moltiplicare due numeri grandi (vedi Test 1).

## Requisiti

**(Windows / macOS / Linux)** Eseguire in un terminale:
```bash
pip install -r requirements.txt
```

Il comando installerà le seguenti librerie, oltre alle loro dipendenze
1.  `gmpy2`
2.  `pandas`
3.  `seaborn`
4.  `matplotlib`

## Licenza

Il codice sorgente di questo progetto è rilasciato sotto licenza MIT - Consultare il file [LICENSE](LICENSE) per i dettagli completi.