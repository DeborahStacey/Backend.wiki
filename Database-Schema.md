##User Info

###UserAccess Table
|       Column       |    Type     | Notes 
|--------------------|-------------|-----------
| usertypeid         | smallserial | not null References usertype.usertypeid
| practicemanagement | boolean     | not null
NOTE: This table will have additional columns for special access to sub systems based on usertypeid's.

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

###Address Table
|   Column   |          Type          |                          Notes                           
|------------|------------------------|--------------------------------------------------------------
| addressid  | bigserial              | not null
| locationid | integer                | not null References location.locationid
| city       | character varying(255) | 
| street     | text                   | not null
| unit       | character varying(25)  | 
| postalcode | character varying(20)  | not null


##Pet Info

###Pet Table
|     Column     |            Type             |                       Notes                       
|----------------|-----------------------------|-------------------------------------------------------
| ownerid        | bigint                      | not null References account.accountif
| petid          | bigserial                   | not null 
| name           | character varying(255)      | not null
| breed          | smallint                    | not null References breed.breedid
| gender         | smallint                    | not null References gender.genderid
| microchip      | boolean                     | not null default false
| fitcat         | boolean                     | not null default false
| dateofbirth    | date                        | 
| weight         | real                        | 
| height         | real                        | 
| length         | real                        | 
| dateofdeath    | date                        | 
| reasonfordeath | text                        | 
| lastupdated    | timestamp                   | automatically updated on an update call
| dateadded      | timestamp                   | default timezone 'EST'
| ribcage        | real                        | 
| leglength      | real                        | 
| lastvisit      | date                        | 
| disease        | character varying(255)      | 
| visible        | boolean                     | default true

###Pet_Cat Table
|  Column  |  Type   |       Notes        
|----------|---------|------------------------
| petid    | bigint  | not null References pet.petid
| declawed | boolean | not null default false
| outdoor  | boolean | not null default false
| fixed    | boolean | not null default false

###FitCat Table
|      Column      |          Type          | Notes 
|------------------|------------------------|-----------
| petid            | bigint                 | not null Regerences pet.petid
| weight           | real                   | 
| steps            | integer                | 
| activerhours     | real                   | 
| inactivehours    | real                   | 
| waterconsumption | real                   | 
| foodconsumption  | real                   | 
| foodbrand        | character varying(255) | 
| name             | character varying(255) |
| description      | text                   | 
| date             | date                   | 

###Accessibility Table
| Column |       Type        | Notes 
|--------|-------------------|-----------
| userid | bigint            | References account.userid
| petid  | bigint            | References pet.petid
| access | pet_accessibility | ENUM(read, write)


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


##Animal Info

###Gender Table
|  Column  |          Type          | Notes 
|----------|------------------------|-----------
| genderid | smallserial            | not null
| name     | character varying(255) | not null

###Animal Table
|    Column    |          Type          |                           Notes                           
|--------------|------------------------|---------------------------------------------------------------
| animaltypeid | smallserial            | not null
| name         | character varying(255) | not null

###Breed Table
|    Column    |          Type          |                          Notes                           
|--------------|------------------------|--------------------------------------------------------------
| animaltypeid | smallint               | not null References animal.animaltype.id
| breedid      | smallserial            | not null 
| name         | character varying(255) | not null


##Other Tables

###Survey_Questions
|   Column   |  Type     |                               Notes                               
|------------|-----------|-----------------------------------------------------------------------
| questionid | bigserial | not null
| answer1    | text      | 
| answer2    | text      | 
| answer3    | text      | 
| answer4    | text      | 
| answer5    | text      | 
| answer6    | text      | 

###Survey_Results
|   Column   |  Type   | Notes 
|------------|---------|------------
| userid     | bigint  | not null References account.userid
| questionid | bigint  | not null References survey_questions.questionid
| answer     | integer | not null
| other      | text    | 