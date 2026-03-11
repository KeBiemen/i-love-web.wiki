leg de termen voor de JavaScript Object Notation uit:
* object: Een verzameling van key value, omgeven door { }
* array: Een geordende lijst van waarden, omgeven door [ ].
* key: en unieke identifier (string) binnen een object.
* value: De gegevens die gekoppeld zijn aan een key (kan een string, number, object, array, boolean, of null zijn).
* string: tekstuele data, omgeven door dubbele aanhalingstekens ("...").
* number: Numerieke waarde (bijv. 42, 3.14).
* boolean: Een waarde die true of false kan zijn.
* null: Een waarde die het ontbreken van een waarde aangeeft.



JSON-begrippen:
* nested:
* schema:
* parse:
* serialize:
* encode:
* decode:
* payload:
* API:
* request:
* response


👉 Experiment 1: Ik wil alle studenten gesorteerd op name | ?sort=name

👉 Experiment 2: Ik wil alle names van studenten die een name hebben die begint met de letter D | person?filter[name][_istarts_with]=d

👉 Experiment 3: Ik wil alle names van studenten die een name hebben die begint met de letter D of K | person?filter[_or][0][name][_istarts_with]=d&filter[_or][1][name][_istarts_with]=k

👉 Experiment 4: Ik wil alle names en birthdates van studenten die een birthdate hebben ingevuld | person?fields=name,birthdate&filter[birthdate][_neq]=null

👉 Experiment 5: Ik wil alle names en birthdates van studenten met een birthdate in 2002 | person?fields=name,birthdate&filter[birthdate][_gte]=2002-01-01&filter[birthdate][_lte]=2002-12-31

👉 Experiment 6: Haal een lijst van alle unieke fav_tag op, en laat zien hoeveel mensen die tag hebben | person?groupBy[]=fav_tag&aggregate[count]=*

11 maart
we hebben 6 experimenten met de query parameter in directus kunnen maken. 
met de liquid filters moet ik nog oefenen. 
