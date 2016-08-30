# Delibarry - dokumentace veřejné API

## Popis parametrů jednotlivých metod
**Tučně** uvedené parametry jsou povinné
***

### Autentizace
Autentizace probíhá pomocí API klíče vygenerovaného v prostředí Delibarry Business.  
Získaný API klíč se přidává jako parametr do každé volané metody.

Položka | Typ | Popis              
---- |:---:|:--- 
**key** | _string_ | API klíč uživatele 

***


### `POST` https://www.delibarry.com/api/getrate
 Metoda: **GetRate** - získání ceny a data dodání zásilky jednotlivých přepravců dle nastavených parametrů

 Položka                 | Typ           | Popis           
 ----------------------- |:-------------:|:--------------- 
 **from**          | _string_ | Odesílatel - kód země podle [ISO 3166-1 alpha-2](https://cs.wikipedia.org/wiki/ISO_3166-1)         
 **to**            | _string_ | Příjemce - kód země podle [ISO 3166-1 alpha-2](https://cs.wikipedia.org/wiki/ISO_3166-1)
 **pickup_date**   | _string_ | Preferované datum vyzvednutí (formát YYYY-MM-DD)          
 **currency**      | _string_ | Kód použité měny podle [ISO 4217](https://cs.wikipedia.org/wiki/ISO_4217)
 **insurance**     | _integer_ | Nastavení pojištění*
 cod | _string_ | Nastavení dobírky* - částka dobírky ve vybrané měně
 **package** | _array_ | Seznam položek/balíků zásilky, obsahuje parametry balíku (viz níže)

_Poznámka_:  
**Nastavení dobírky** - zasílání na dobírku je možné pouze pro přepravce **_InTime CZ_** a **_GLS CZ_**    
**Nastavení pojištění** - Hodnoty: **`0`**-nezahrnovat pojištění, **`1`**-zahrnout pojištění, výchozí:**`1`**  


> ### Package - parametry položek
> Položky jsou uváděny jako asociativní pole obsahující rozměry balíku a jeho hmotnost.

 Položka                 | Typ           | Popis           
 ----------------------- |:-------------:|:--------------- 
 **weight**          | _number_ | hmotnost balíku v kg
 size1          | _number_ | délka balíku v cm
 size2          | _number_ | šířka balíku v cm
 size3          | _number_ | výška balíku v cm
 _Poznámka:_ Nutnost uvádět rozměry balíku pro přesný výpočet ceny se liší podle jednotlivých přepravců.

***
_**Příklad volání:**_

```
curl -v –X POST https://www.delibarry.com/api/getrate \
-H "Content-Type:application/json" \
-d '{
  "key" : "[YOUR API KEY]",
  "from" : "CZ",
  "to" : "CZ",
  "currency" : "CZK",
  "shipment_value" : 3400,
  "insurance" : 1,
  "cod" : 150
  "pickup_date": "2016-05-30",
  "package" : [
    {
      "weight": 2, 
      "size1": 30, 
      "size2":20, 
      "size3":30
    }
  ]
}'
```

#### Návratové hodnoty
 Položka                 | Typ           | Popis           
 ----------------------- |:-------------:|:--------------- 
 **operators**          | _array_ | Přehled dostupných operátorů pro zadané parametry zásilky (viz níže)
 **balance**            | _array_ | Aktuální stav kreditu uživatele (viz níže)

> #### Operators - parametry

 Položka                 | Typ           | Popis           
 ----------------------- |:-------------:|:--------------- 
 **id**          | _integer_ | ID přepravce
 **name**            | _string_ | Název přepravce
 **pickup_time_real**            | _string_ | Datum vyzvednutí podle požadavku uživatele
 **pickup_time_first_available** | _string_ | Nejbližší možné datum vyzvednutí
 **delivery_time**            | _string_ | Předpokládané datum doručení 
 **currency**            | _string_ | Použitá měna
 total_amount            | _number_ | Celková cena přepravy
 price_from          | _number_ | Nejnižší cena v případě, kdy přepravce vyžaduje přesnější parametry zásilky  (upřesnění požadavků se nachází v parametru error)
 error    | _string_ | Chybové hlášky

> #### Balance - parametry

 Položka                 | Typ           | Popis           
 ----------------------- |:-------------:|:--------------- 
 **amount**          | _number_ | Hodnota zbývajícího kreditu
 **currency**          | _string_ | Měna kreditu


***
_**Příklad návratových hodnot:**_
```json
{
  "operators": [
    {
      "id": "2",
      "name": "InTime",
      "pickup_time_real": "2016-05-30",
      "delivery_time": "2016-06-01",
      "total_amount": 179,
      "currency": "CZK",
      "pickup_time_first_available": "2016-05-26"
    },
    {
      "id": "3",
      "name": "GLS",
      "pickup_time_real": "2016-05-30",
      "delivery_time": "2016-06-01",
      "total_amount": 340,
      "currency": "CZK",
      "pickup_time_first_available": "2016-05-26"
    },
    {
      "id": "7",
      "name": "TNT express",
      "pickup_time_real": "2016-05-30",
      "delivery_time": "2016-05-31",
      "currency": "CZK",
      "error": "REQUIRED_PACKAGE_SIZE",
      "price_from": 130,
      "pickup_time_first_available": "2016-05-25"
    }
  ],
  "balance": {
    "amount": "6790",
    "currency": "CZK"
  }
}
```
***

### `POST` https://www.delibarry.com/api/createshipment
 Metoda: **CreateShipment** - vytvoření objednávky pro konkrétního přepravce a zásilku

 Položka                 | Typ           | Popis           
 ----------------------- |:-------------:|:--------------- 
 **operator_code** | _integer_ | ID požadovaného operátora
 **pickup_address_id** | _array_ | ID adresy odesílatele / svozového místa
 **recipient**          | _array_ | Příjemce - adresa (viz níže)
 **currency**          | _string_ | Kód měny
 discount         | _string_ | Kód slevového voucheru
 pickup_date          | _string_ | Preferované datum vyzvednutí, pokud není nastaveno, použije se nejbližší možné datum
 timezone          | _string_ | Časová zóna
 documents          | _integer_ | Zásilka obsahuje pouze dokumenty (**`0`**-NE, **`1`**-ANO), výchozí hodnota:**`0`**
 cod          | _number_ | Hodnota dobírky*
 customer_reference          | _integer_ | Zákazníkův identifikátor zásilky, který slouží současně jako variabilní symbol při vyplácení dobírek*
 insurance          | _integer_ | Nastavení pojištění*
 shipment_value          | _array_ | Hodnota zásilky
 **package** | _array_ | Seznam položek/balíků zásilky, obsahuje parametry balíku (viz níže)

_Poznámka_:  
**Nastavení dobírky** - zasílání na dobírku je možné pouze pro přepravce **_InTime CZ_** a **_GLS CZ_**    
**Nastavení pojištění** - Hodnoty: **`0`**-nezahrnovat pojištění, **`1`**-zahrnout pojištění, výchozí:**`1`**  

> ### Recipient - parametry adresy příjemce
> Položky jsou uváděny jako asociativní pole definující příjemce a jeho adresu

 Položka                 | Typ           | Popis           
 ----------------------- |:-------------:|:--------------- 
 **firstname**          | _string_ | Jméno
 **lastname**          | _string_ | Příjmení
 **address**          | _string_ | Adresa a číslo popisné
 **city**          | _string_ | Město
 **postalcode**          | _string_ | Poštovní směrovací číslo
 **country**          | _string_ | Země - kód země podle [ISO 3166-1 alpha-2]
 **phone_prefix**          | _string_ | Telefonní předčíslí země/státu
 **phone**          | _string_ | Telefonní číslo
 **email**          | _string_ | E-mail

> ### Package - parametry položek zásilky
> Položky jsou uváděny jako asociativní pole obsahující rozměry balíku, jeho hmotnost, obsah a hodnotu.

 Položka                 | Typ           | Popis           
 ----------------------- |:-------------:|:--------------- 
 **weight**          | _number_ | hmotnost balíku v kg
 content          | _string_ | popis položky
 value          | _number_ | hodnota položky*
 size1          | _number_ | délka balíku v cm*
 size2          | _number_ | šířka balíku v cm*
 size3          | _number_ | výška balíku v cm*
 _Poznámka 1:_ Nutnost uvádět rozměry balíku pro přesný výpočet ceny se liší podle jednotlivých operátorů.  
 _Poznámka 2:_ Lze uvést celkovou cenu zásilky pouze v parametru shipment_value.

***
_**Příklad volání:**_

```
curl -v –X POST https://www.delibarry.com/api/createshipment \
-H "Content-Type:application/json" \
-d '{
  "key" : "[YOUR API KEY]",
  "pickup_address_id" : 3,
  "recipient":{
    "firstname": "Jan",
    "lastname": "Novák",
    "address": "Dělnická 12",
    "city": "Praha 7",
    "country": "170 00",
    "phone_prefix": "+420",
    "phone": "123 456 789",
    "email": "jan.novak@testmail.com",
   },
  "currency" : "CZK",
  "insurance" : 1,
  "cod" : 150
  "pickup_date": "2016-05-30",
  "package" : [
    {
      "weight": 2, 
      "size1": 30, 
      "size2":20, 
      "size3":30,
      "content": "Toner do tiskarny",
      "value" : 1200
    }
  ]
}'
```
#### Návratové hodnoty
 Položka                 | Typ           | Popis           
 ----------------------- |:-------------:|:--------------- 
 **responseCode**          | _integer_ | Kód stavu požadavku
 **message**          | _string_ | Zpráva o úspěšnosti
 **trackingNumber**   | _integer_ | Číslo objednávky
 **token**   | _string_ | Unikátní token objednávky

***
_**Příklad návratových hodnot:**_
```json
{
 "responseCode" : 1,
 "message" : "shipment created",
 "trackingNumber" : "312258"
}
```
***

### `GET` https://www.delibarry.com/api/getlabels
 Metoda: **GetLabels** - vrací URL adresu pro stažení štítků k odpovídající zásilce


 Položka                 | Typ           | Popis           
 ----------------------- |:-------------:|:--------------- 
 **token**          | _string_ | Unikátní token objednávky

***
_**Příklad volání:**_

```
curl -v –X GET https://www.delibarry.com/api/getlabels?token=6t2h4ad6h1dt6shd1g5d2s3
```

#### Návratové hodnoty
 Položka                 | Typ           | Popis           
 ----------------------- |:-------------:|:--------------- 
 **url**          | _string_ | URL pro stažení štítku/štítků ve formátu PDF nebo ZIP

***
_**Příklad návratových hodnot:**_
```json
{
 "url" : "https://www.delibarry.com/labels/intime_as654dfsd456f4s.pdf"
}
```
```json
{
 "url" : "https://www.delibarry.com/labels/labels_as654dfsd456f4s.zip"
}
```
