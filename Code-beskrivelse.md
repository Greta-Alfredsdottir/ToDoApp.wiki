# Her beskriver vi den code vi bruger
Du kan finde Flowchart her:[Her](https://www.figma.com/board/JSI6xzTrqTzSMTxhCQDV7u/ToDoapp?node-id=0-1&t=Bj0QtG8ydzdiBJPj-1) 

# Code beskrivelse

## Hent data i localeStorage, med det tilsendte navn
        Er der data?
* Ja: Send data videre til evaluation
* Nej: Lave en tomt data sæt, gem det og send det videre til evaluation.

## Evaluation data, kræver at modtage data
* Data som kommer fra "Hent data" skal være mere en 0, for at vise gamle liste.
* Hvis "Hent data" er mindre en 0, skal der tilbydes at lave en ny liste.