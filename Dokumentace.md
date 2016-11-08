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
	"key" : "[your API key]",
	"from" : "CZ",
	"to" : "CZ",
	"currency" : "CZK",
	"shipment_value" : 3400,
	"insurance" : 1,
	"cod" : 150,
	"pickup_date": "2016-09-30",
	"package": [{"weight": 2, "size1": 30, "size2":20, "size3":30}]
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
 **pickup_address_id** | _integer_ | ID adresy odesílatele / svozového místa (pro jeho získání kontaktujte zákaznickou podporu)
 **recipient**          | _array_ | Příjemce - adresa (viz níže)
 **currency**          | _string_ | Kód měny
 sender          | _array_ | Odesílatel - adresa odesílatele na štítku (viz níže)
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
**Nastavení dobírky** - zasílání na dobírku je možné pouze pro přepravce **_InTime CZ_**, **_PPL_** a **GLS CZ**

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

> ### Sender - parametry adresy odesílatele 
> Položky jsou uváděny jako asociativní pole definující odesílatele a jeho adresu uváděnou na štítku zásilky 
**(nyní pouze pro PPL štítky)**

 Položka                 | Typ           | Popis           
 ----------------------- |:-------------:|:--------------- 
 **firstname**          | _string_ | Jméno
 **lastname**          | _string_ | Příjmení
 **address**          | _string_ | Adresa a číslo popisné
 **city**          | _string_ | Město
 **postalcode**          | _string_ | Poštovní směrovací číslo
 **country**          | _string_ | Země - kód země podle [ISO 3166-1 alpha-2]
 company          | _string_ | Firma, společnost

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
  "key" : "[your API key]", 
  "operator_code" : 14,
  "pickup_address_id" : 13,
  "recipient":{
    "firstname": "Jan",
    "lastname": "Novák",
    "address": "Dělnická 12",
    "city": "Praha 7",
    "postalcode": "170 00",
    "country": "CZ",
    "phone_prefix": "+420",
    "phone": "123 456 789",
    "email": "jan.novak@testmail.com"
   },
  "currency" : "CZK",
  "insurance" : 1,
  "pickup_date": "2016-09-30",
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
 **orderId**   | _integer_ | Číslo objednávky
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
 **tokens**          | _string_ | Unikátní token objednávky (v případě více tokenů je lze oddělit čárkou)

***
_**Příklad volání:**_

```
curl -v –X GET https://www.delibarry.com/api/getlabels?tokens=d41d8cd98f00b204e9800998ecf8427e,912ec803b2ce49e4a541068d495ab570
```

#### Návratové hodnoty
 Položka                 | Typ           | Popis           
 ----------------------- |:-------------:|:--------------- 
 **result**          | _array_ | pole s daty štítků
 **not_found**          | _array_ | seznam nenalezených/nedostupných štítků

> ### Result - pole s daty štítků
 Položka                 | Typ           | Popis           
 ----------------------- |:-------------:|:--------------- 
 token          | _string_ | unikátní token objednávky
 fileType          | _string_ | MIME typ souboru v položce content
 content          | _base64_ | data štítku zakódována do Base64
 _Poznámka 1:_ Štítky jsou standardně poskytovány ve formátu PDF.


***
_**Příklad návratových hodnot:**_
```json
{
  "result": [
    {
      "token": "0e9456d75a5e589eb50cc13af0712086",
      "fileType": "application/pdf",
      "content": "JVBERi0xLjMKMSAwIG9iago8PCAvVHlwZSAvQ2F0YWxvZwovT3V0bGluZXMgMiAwIFIKL1...iUlRU9GCg=="
    }
  ],
  "not_found": [
    "d41d8cd98f00b204e9800998ecf8427e",
    "912ec803b2ce49e4a541068d495ab570"
  ]
}
```


### `GET` https://www.delibarry.com/api/tracking
 Metoda: **Tracking** - vrací informace o sledování zásilky


 Položka                 | Typ           | Popis           
 ----------------------- |:-------------:|:--------------- 
 **token**          | _string_ | Unikátní token objednávky

***
_**Příklad volání:**_

```
curl -v –X GET https://www.delibarry.com/api/tracking?token=6t2h4ad6h1dt6shd1g5d2s3
```

#### Návratové hodnoty
 Položka                 | Typ           | Popis           
 ----------------------- |:-------------:|:--------------- 
 **state**          | _string_ | stav objednávky
 **result**          | _array_ | informace o sledování zásilky
 **code**          | _string_ | interní kód aktuálního stavu
 **name**          | _string_ | popis kontrolního bodu
 **date**          | _string_ | den zápisu kontrolního bodu
 **time**          | _text_ | čas zápisu kontrolního bodu


***
_**Příklad návratových hodnot:**_
```json
  
{
    "state": "delivered",
    "result": [
        {
            "code": "PU",
            "name": "Prague - Shipment Collected From Customer",
            "date": "Mon 06.06.2016",
            "time": "14:09"
        },
        {
            "code": "DH",
            "name": "Prague - Shipment Received At Tnt Location",
            "date": "Mon 06.06.2016",
            "time": "16:54"
        },
        {
            "code": "CI",
            "name": "Prague - Shipment Received At Origin Depot.",
            "date": "Mon 06.06.2016",
            "time": "17:02"
        },
        {
            "code": "TR",
            "name": "Prague - Shipment In Transit.",
            "date": "Mon 06.06.2016",
            "time": "17:04"
        },
        {
            "code": "OS",
            "name": "Prague - Shipment In Transit.",
            "date": "Mon 06.06.2016",
            "time": "22:16"
        },
        {
            "code": "TR",
            "name": "Nuernberg Hub - Shipment In Transit.",
            "date": "Tue 07.06.2016",
            "time": "07:28"
        },
        {
            "code": "AS",
            "name": "Northampton Hub - Shipment Received At Transit Point.",
            "date": "Wed 08.06.2016",
            "time": "17:35"
        },
        {
            "code": "TR",
            "name": "Northampton Hub - Shipment In Transit.",
            "date": "Wed 08.06.2016",
            "time": "17:49"
        },
        {
            "code": "IR",
            "name": "Worcester - Shipment Received At Tnt Location",
            "date": "Thu 09.06.2016",
            "time": "00:53"
        },
        {
            "code": "OD",
            "name": "Worcester - Out For Delivery.",
            "date": "Thu 09.06.2016",
            "time": "07:09"
        },
        {
            "code": "OK",
            "name": "Worcester - Shipment Delivered In Good Condition. <strong>Signed by: jan novak<\/strong>",
            "date": "Thu 09.06.2016",
            "time": "08:00"
        }
    ]
}
```