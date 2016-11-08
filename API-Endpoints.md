#URL: [cat.ddns.net/Backend/api.php](http://cat.ddns.net/Backend/api.php)

##Table of Contents
1. [User Endpoints](#user-endpoints)
   1. [Register User](#-register-user-)
   2. [User Login](#-user-login-)
   3. [Check Authentication](#-check-authentication-)
2. [Pet Endpoints](#pet-endpoints)
   1. [Create Pet](#-create-pet-)
   2. [Get Pets](#-get-pets-)
   3. [Get Pet](#-get-pet-)
   4. [Share Pet](#-share-pet-)
3. [Location Endpoints](#location-endpoints)
   1. [Get Countries](#-get-countries-)
   2. [Get Locations](#-get-locations-)
4. [Animal Endpoints](#animal-endpoints)
   2. [Get Animals](#-get-animals-)
   3. [Get Breeds](#-get-breeds-)
   4. [Get Genders](#-get-genders-)

##User Endpoints

####==== Register User ====

/user/register

Method: POST

    Body:
    {
        "email": "fakeEmail@mymail.com",
        "password": "Test123",
        "firstName": "Devin",
        "lastName": "Dagg",
        "address": {
            "street": "1234 Gordon Street",
            "unit": " ",
            "city": "Guelph",
            "postalCode": "N1G 5C3",
            "locationID": 13
        }
    }
    Response: 201, 
    {
        "success": true
    }

####==== User Login ====

/user/login

Method: POST

    Body:
    {
        "email": "myEmail@mail.com",
        "password": "Test123"
    }

    Response: 200, 
    {
        "success": true
    }

####==== Change Password ====

/user/changePassword

Method: PUT

    Body:
    {
        "currentPassword": "Test123",
        "newPassword": "NewPassword123"
    }

    Response: 201, 
    {
        "success": true
    }

####==== Check Authentication ====
Temporary Endpoint

/user/authenticated

Method: GET

    Response: 200, 
    {
        "success": true
        "message": "Successfully authenticated"
    }

[Back to top](#)

##Location Endpoints

####==== Get Countries ====
/address/countries

Method: GET

    Response: 200, 
    {
      "success": true,
      "countries": [
        {
          "id": 1,
          "name": "Canada"
        },
        {
          "id": 2,
          "name": "United States"
        }, ...
      ]
    }

####==== Get Locations ====
/address/{countryID}/locations

Method: GET

    Response: 200, 
    {
      "success": true,
      "locations": [
        {
          "id": 1,
          "name": "Quebec"
        },
        {
          "id": 2,
          "name": "Prince Edward Island"
        },
        {
          "id": 3,
          "name": "Nova Scotia"
        }, ...
      ]
    }

[Back to top](#)

##Pet Endpoints

####==== Create Pet ====
/pet/create

Method: POST

    Body:
    {
        "name": "Fluffy",
        "breed": 1,
        "gender": 1,
        "dateOfBirth": "2016-10-23",
        "weight": 15.2,
        "height": 5.12,
        "length": 13.56
    }


    Response: 200, 
    {
        "success": true
    }


####==== Get Pets ====
/pet/pets

Method: GET

    Response: 200, 
    {
        "success": true,
        "personal": [
            {
                "petid": 22,
                "name": "Zoe",
                "gender": 1,
                "firstname": "Devin",
                "lastname": "Dagg",
                "lastupdated": "2016-11-02"
            },
            {
                "petid": 23,
                "name": "BunBun",
                "gender": 2,
                "firstname": "Devin",
                "lastname": "Dagg",
                "lastupdated": "2016-11-05"
            }, ...
        ],
        "shared": [
            {
                "petid": 26,
                "name": "Fankie",
                "gender": 1,
                "firstname": "Bob",
                "lastname": "Builder",
                "lastupdated": "2016-11-08"
            }, ...
        ]
    }


####==== Get Pet ====
/pet/view/{petID}

Method: GET

    Response: 200, 
    {
        "success": true,
        "pet": {
            "name": "Zoe",
            "breedid": 1,
            "gender": 1,
            "dateofbirth": "2016-10-23",
            "weight": "7.2",
            "height": "12.2",
            "length": "24.65"
        }
    }

####==== Share Pet ====
/pet/accessibility

Method: POST

    Body:
    {
        "email": "fakeEmail@mymail.com",
        "petID": "1",
        "access": "write"
    }

    Response: 201, 
    {
        "success": true
    }

[Back to top](#)


##Animal Endpoints

####==== Get Animals ====
/animal/animals

Method: GET

    Response: 200,
    {
        “success”: true,
        “animals”: [
            {
                “id”: 1,
                “name”: "Cat"
            },
            {
                “id”: 2,
                “name”: "Dog"
            },
            {
                “id”: 3,
                “name”: "Bird"
            }, ...
        ]
    }

####==== Get Breeds ====
/animal/{animalID}/breeds

Method: GET

    Response: 200,
    {
        “success”: true,
        “breeds”: [
            {
                “id”: 1,
                “name”: "Persian"
            },
            {
                “id”: 2,
                “name”: "Maine Coon"
            },
            {
                “id”: 3,
                “name”: "Exotic"
            }, ...
        ]
    }


####==== Get Genders ====
/animal/genders

Method: GET

    Response: 200,
    {
        “success”: true,
        “genders”: [
            {
                “id”: 1,
                “name”: "Male"
            },
            {
                “id”: 2,
                “name”: "Female"
            }, ...
        ]
    }

[Back to top](#)