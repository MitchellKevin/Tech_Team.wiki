# Coding standards
## Variabelen bovenaan
Houd declaraties van variabelen bovenaan hun scope. Dit voorkomt verwarring en zorgt voor een duidelijke structuur.

## Gebruik Aanhalingsteken (")

Slecht
`const bericht = 'Hallo wereld!';
`

Goed
`const bericht = "Hallo wereld!";
`


## Naamgeving van variabelen (camelCase)
Gebruik camelCase voor variabelen en functienamen.

Slecht
`let Ik_heb_een_telefoon = true;
`

Goed
`let ikHebEenTelefoon = true;
`

## Functies onderaan

Goed
`const gebruikers = [];

function voegGebruikerToe(naam) {
  gebruikers.push(naam);
}
`

## Werken met EJS
Zorg dat er gewerkt wordt met EJS en niet met html

## Functions should do one thing
Schrijf functies die slechts één taak uitvoeren.

## Vermijd dubbele code
Houd de code DRY (don't repeat yourself). Dit voorkomt overbodige en chaotische code.

## Vermijd negatieve conditionals
