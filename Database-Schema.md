##User Info

###Address Table
|   Column   |          Type          |                          Notes                           
|------------|------------------------|--------------------------------------------------------------
| addressid  | bigserial              | not null
| locationid | integer                | not null References location.locationid
| city       | character varying(255) | 
| street     | text                   | not null
| unit       | character varying(25)  | 
| postalcode | character varying(20)  | not null


###UserType Table
|    Column     |          Type          |                           Notes                           
|---------------|------------------------|---------------------------------------------------------------
| usertypeid    | smallserial            | not null 
| referencename | character varying(255) | not null


###Account Table
|     Column     |            Type             |                        Notes                         
|----------------|-----------------------------|----------------------------------------------------------
| userid         | bigserial                   | not null
| addressid      | bigint                      | not null References address.addressid
| usertype       | smallint                    | not null default 1 References usertype.usertypeid
| email          | character varying(255)      | not null
| firstname      | character varying(255)      | not null
| lastname       | character varying(255)      | not null
| phonenumber    | character varying(255)      | 
| password       | text                        | not null
| dateregistered | timestamp without time zone | not null default timezone 'EST'


##Locations & Countries

###Country Table
|   Column    |          Type          |                          Notes                          
|-------------|------------------------|-------------------------------------------------------------
| countryid   | smallserial            | not null
| countryname | character varying(255) | not null

###Location Table
|    Column    |          Type          |                           Notes                           
|--------------|------------------------|---------------------------------------------------------------
| countryid    | smallint               | not null References country.countryid
| locationid   | serial                 | not null 
| locationname | character varying(255) | not null


##Pet Information

###Pet Table
|     Column     |            Type             |                       Notes                       
|----------------|-----------------------------|-------------------------------------------------------
| ownerid        | bigint                      | not null References account.accountif
| petid          | bigserial                   | not null 
| name           | character varying(255)      | not null
| breedid        | smallint                    | not null References breed.breedid
| gender         | smallint                    | not null References gender.genderid
| microchip      | boolean                     | not null default false
| fitcat         | boolean                     | not null default false
| dateofbirth    | date                        | 
| weight         | real                        | 
| height         | real                        | 
| length         | real                        | 
| dateofdeath    | date                        | 
| reasonfordeath | text                        | 
| lastupdated    | timestamp                   | 
| dateadded      | timestamp                   | default timezone 'EST'

###FitCat Table
|      Column      |          Type          | Modifiers 
|------------------|------------------------|-----------
| petid            | bigint                 | not null Regerences pet.petid
| weight           | real                   | 
| steps            | integer                | 
| activerhours     | real                   | 
| inactivehours    | real                   | 
| waterconsumption | real                   | 
| foodconsumption  | real                   | 
| foodbrand        | character varying(255) | 
| description      | text                   | 
| date             | date                   | 

###Gender Table
|  Column  |          Type          | Modifiers 
|----------|------------------------|-----------
| genderid | smallserial            | not null
| name     | character varying(255) | not null

###Animal Table
|    Column    |          Type          |                           Modifiers                           
|--------------|------------------------|---------------------------------------------------------------
| animaltypeid | smallserial            | not null
| name         | character varying(255) | not null

###Breed Table
|    Column    |          Type          |                          Modifiers                           
|--------------|------------------------|--------------------------------------------------------------
| animaltypeid | smallint               | not null References animal.animaltype.id
| breedid      | smallserial            | not null 
| name         | character varying(255) | not null