# Esercizi-C-plusplus


Esercizi C++: Puntatori, Allocazione Dinamica e Distruttori
1. Puntatori a Oggetti e Allocazione Base
Crea una classe Sensore con un attributo privato int id e un metodo void leggi(). Nel main, dichiara un oggetto sullo stack e un puntatore a Sensore. Prima fai puntare il puntatore all'oggetto sullo stack e chiama leggi() tramite l'operatore freccia (->). Successivamente, alloca dinamicamente un secondo Sensore sull'heap con new, invoca leggi() e libera correttamente la memoria con delete, assicurandoti che il distruttore stampi un messaggio di conferma.

2. Puntatori a Campi Dati
Definisci una classe Prodotto con due attributi pubblici: double prezzoNetto e double prezzoLordo. Nel main, crea un'istanza di Prodotto e dichiara un puntatore a membro (double Prodotto::*ptrPrezzo). Usa questo puntatore per assegnare prima un valore a prezzoNetto e poi, riassegnando il puntatore, a prezzoLordo. Ripeti l'operazione utilizzando un oggetto Prodotto allocato dinamicamente (combinando l'operatore ->*) e ricorda di deallocarlo.

3. Selezione del Costruttore su Heap
Realizza una classe Connessione con tre costruttori:
Costruttore di default (imposta IP a "127.0.0.1" e porta a 80).
Costruttore con un parametro string ip (porta di default 8080).
Costruttore con due parametri (string ip, int porta).
Alloca dinamicamente tre oggetti Connessione usando rispettivamente tutti e tre i costruttori. Stampa lo stato di ciascuna connessione e dealloca tutti e tre i puntatori, verificando nel distruttore quale IP viene disconnesso.

4. Puntatori a Funzioni e Callback
Scrivi due funzioni globali int somma(int a, int b) e int moltiplica(int a, int b). Crea una classe Calcolatrice che possiede un attributo privato di tipo puntatore a funzione (int (*operazione)(int, int)). Implementa un metodo void setOperazione(...) e un metodo int esegui(int x, int y) che invoca la funzione puntata. Testa la classe allocandola dinamicamente e cambiando operazione a runtime.

5. Oggetti dentro Oggetti e Ordine di Costruzione/Distruzione
Crea una classe Motore (con costruttore parametrico int cilindrata e distruttore con log) e una classe Automobile che contiene un oggetto Motore come membro privato (composizione per valore). Il costruttore di Automobile deve ricevere string modello e int cilindrata, passando quest'ultimo al costruttore di Motore tramite la member initializer list. Alloca e dealloca dinamicamente un'istanza di Automobile e osserva a console l'ordine esatto in cui vengono chiamati costruttori e distruttori.

6. Composizione Dinamica e Distruttori
Modifica l'esercizio precedente in modo che Automobile contenga un puntatore a Motore (Motore* m) anziché un oggetto per valore. Nel costruttore di Automobile, alloca dinamicamente il Motore sull'heap. Implementa il distruttore di Automobile assicurandoti di deallocare m per evitare memory leak. Verifica che alla chiamata di delete autoPtr vengano distrutti entrambi gli oggetti.

7. Array di Puntatori a Oggetti
Crea una classe Dipendente con nome e stipendio. Nel main, dichiara un array statico di 4 puntatori a Dipendente (Dipendente* team[4]). Alloca dinamicamente ciascun dipendente usando costruttori diversi (es. stagista senza stipendio, senior con stipendio). Scrivi un ciclo per stampare i dati di tutti i dipendenti e un secondo ciclo per deallocare correttamente ogni singolo elemento dell'array.

8. Array Dinamico di Puntatori a Oggetti
Chiedi all'utente un numero intero N a runtime. Alloca dinamicamente un array di N puntatori a oggetti di tipo Libro (Libro** libreria = new Libro*[N]). Popola ogni cella allocando un nuovo oggetto Libro. Stampa i titoli e poi esegui la pulizia della memoria nel corretto ordine inverso: prima dealloca ogni singolo Libro* con delete, e infine dealloca l'array di puntatori con delete[].

9. Puntatori a Campi Dati e Funzioni in un Sistema di Filtraggio
Crea una classe Studente con tre campi pubblici: double votoScritto, double votoOrale e double votoProgetto. Scrivi due funzioni globali di valutazione: bool isSufficiente(double v) (v >= 18) e bool isEccellente(double v) (v >= 28). Crea una funzione analizzaStudenti che accetta:
Un array di puntatori a Studente (Studente** classe, int size)
Un puntatore a membro della classe Studente (double Studente::*campoDaValutare)
Un puntatore a funzione di criterio (bool (*criterio)(double))
La funzione deve stampare gli studenti che soddisfano il criterio scelto sul campo specifico. Gestisci creazione e distruzione dinamica dell'array di studenti nel main.

10. Architettura Completa: Gestore di Task con Risorse Annidate
Progetta un sistema composto da tre classi:
Buffer: alloca dinamicamente un array di int di dimensione dim nel costruttore e lo libera nel distruttore.
Task: contiene un puntatore a un oggetto Buffer (allocato dinamicamente), un campo pubblico int priorita e un puntatore a funzione void (*onComplete)(int) (callback eseguita al termine del task).
Scheduler: contiene un array dinamico di puntatori a Task (Task** coda, capacità massima maxTasks).
Implementa metodi nello Scheduler per aggiungere Task (selezionando diversi costruttori di Task), eseguire i task (invocando onComplete e passando il valore del campo priorita letto tramite un puntatore a campo int Task::*) e un distruttore per Scheduler che garantisca zero memory leak (distruggendo i Task, i relativi Buffer interni e l'array coda).
