RA3

---
MAJUSCULES: aquelles paraules son paraules reservades del llenguatge (SELECT, CREATE, DROP) 

MINUSCULES: Descriure alguna cosa que no esta reservada com per exemple el nom de una taula (CREATE clients)

CLAUDATORS [ ] Vol dir que es opcional

CLAUS {} Vol dir que es obligatori, pero aixo es per a cuan ell diu a algun enunciat o algo pos saberu pero no se posa a una comanda

Punts sunspensius ... vol dir repeticio, exemple: "SELECT columna [,columna] ... FROM taula"

![[Pasted image 20261130121444.png]]


CLAU FORANA: REFERENCES (CASCADE| SET NULL| NO ACTION) --> CASCADE: sesborra el mag i el animal que te el mag. SET NULL: es borra el mag pero l'animal no, i agafara el valor null a la clau. NO ACTION: no fa res ,impedeix cualsevol accio.

S'apliquen per a ON DELETE i ON UPDATE. si no sespesifica ninguna de les dos es posa per defecte "NO ACTION".

A ORACLE ON UPDATE NO EXISTEIX. SE FA EN UN TRIGER 

![[Pasted image 20261214122856.png]]