# Vrlo kratki uvod i što je Gödel-Löb sustav
Kad proradi, ovo će biti algoritam za automatsku izgradnju teoremstva sustava Gödel-Löb (GL) (theoremhood, skup {x | wff(x) && GL |- x}). Radit će bilo gdje gdje postoji noviji C++ kompajler, bez dodatnih biblioteka.

Gödel-Löb je sustav normalne modalne logike koji zahvaća logiku relacije "Dokazivo" PA u točno onoj mjeri u kojoj ju zahvaća i sam PA (v. Solovay)

Uz to ima Kripke-Kangerovu semantiku ([F], klasa konverzno dobro utemeljenih tranzitivnih okvira) s obzirom na koju je pouzdan i slabo potpun. Za svaki ne-teorem GL postoji konačni model na nosaču [F] koji ju ne ispunjava, pa postoji efektivna procedura za provjeru teoremstva.

Alternativno i ovdje korišteno, semantička stabla (semantički tableux) za GL daju efikasniju efektivnu proceduru za provjeru teoremstva. 

# Što je sadržano

* Generator formula koji permutira moguće WFF-ove u GL.
* Izgradnja stabla za provjeru dane WFF F (vrijedi li GL |- F)

# Zašto

Ako ne budem kreativniji od implementiranja algoritama, ovo je kandidat za moj završni rad na preddip studiju.
U svakom slučaju mislim da je GL teoremstvo vrlo uzbudljivo zbog svoje apstraktnosti, u prvom poglavlju The Logic of Provability G. Boolosa dani su izvodi nekih zanimljivijih teorema.