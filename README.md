# S-Robot

**Una piattaforma sperimentale per l'apprendimento per rinforzo applicato alla robotica.**

S-Robot è un progetto aperto dedicato allo studio e alla sperimentazione di algoritmi di apprendimento per il controllo di sistemi robotici.

L'obiettivo è sviluppare una filiera di addestramento semplice, modulare e riproducibile, che integri simulazione fisica, reti neurali e apprendimento per rinforzo (*reinforcement learning*).

Il progetto si basa sull'integrazione di due strumenti principali:

- **MuJoCo**, per la simulazione della dinamica del robot e delle sue interazioni con l'ambiente.
- **ReLe**, una libreria per reti neurali sviluppata in C, che sarà estesa per supportare algoritmi di apprendimento per rinforzo.

La filiera di addestramento prevede che una rete neurale riceva osservazioni dai sensori simulati e produca comandi per gli attuatori. L'ambiente evolve secondo le leggi della fisica e restituisce nuove osservazioni, dalle quali viene calcolata una ricompensa utilizzata per aggiornare la policy.

Un principio centrale del progetto è **utilizzare, per quanto possibile, ricompense ricavabili da misure fisiche effettivamente disponibili sul robot**, evitando di dipendere da informazioni privilegiate del simulatore.

Questo approccio intende facilitare il successivo trasferimento delle policy apprese dalla simulazione al robot fisico (*sim-to-real*).