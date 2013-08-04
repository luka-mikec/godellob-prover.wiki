# Vrlo kratak uvod; što je Gödel-Löb sustav
Kad proradi, ovo će biti impl. algoritma za automatsku izgradnju teoremstva Gödel-Löb sustava (sustav GL) (theoremhood, skup {x | wff(x) && GL |- x}). Radit će bilo gdje gdje postoji noviji C++ kompajler, bez dodatnih biblioteka.

Gödel-Löb sustav je sustav normalne modalne logike koji zahvaća logiku relacije "dokazivo" PA (odnosno svih aritmetika prvog reda koje interpretiraju Robinsonovu) u točno onoj mjeri u kojoj ju zahvaća i sam PA (v. Solovay)

Za GL postoji Kripke-Kangerova semantika ([F], klasa konverzno dobro utemeljenih tranzitivnih okvira) s obzirom na koju je pouzdan i slabo potpun. Za svaki ne-teorem GL postoji konačni model na nosaču [F] koji ju ne ispunjava, pa postoji efektivna procedura za provjeru teoremstva.

Alternativno i ovdje korišteno, semantička stabla (semantički tableux) za GL daju efikasniju efektivnu proceduru za provjeru teoremstva. 

# Što je [što će biti] sadržano

* Generator formula koji permutira moguće WFF-ove u GL.
* Izgradnja stabla za provjeru dane WFF F (vrijedi li GL |- F)
* Veeelike baze dokazanih teorema

# Zašto

Ako ne budem kreativniji od implementiranja algoritama, ovo je kandidat za moj završni rad na preddip studiju.

U svakom slučaju mislim da je GL teoremstvo vrlo uzbudljivo zbog svoje apstraktnosti. Za primjere, u prvom poglavlju The Logic of Provability G. Boolosa dani su izvodi nekih zanimljivijih teorema.