#URL: [cat.ddns.net/Backend/api.php](http://cat.ddns.net/Backend/api.php)

##Table of Contents
1. [User Endpoints](#user-endpoints)
   1. [Register User](#-register-user-)
   2. [User Login](#-user-login-)
   3. [Check Authentication](#-check-authentication-)
2. [Location Endpoints](#location-endpoints)
   1. [Get Countries](#-get-countries-)
   2. [Get Locations](#-get-locations-)
3. [Animal Endpoints](#animal-endpoints)
   1. [Get Animals](#-get-animals-)
   2. [Get Breeds](#-get-breeds-)
   3. [Get Genders](#-get-genders-)
4. [Pet Endpoints](#pet-endpoints)
   1. [Create Pet](#-create-pet-)

##User Endpoints

####==== Register User ====

/user/register

Method: POST

    body:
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

    body:
    {
        "email": "myEmail@mail.com",
        "password": "Test123",
    }

    Response: 200, 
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
