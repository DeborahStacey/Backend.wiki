URL "cat.ddns.net/Backend/api.php"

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
      "countries": [
        {
          "id": 1,
          "name": "Canada"
        },
        {
          "id": 2,
          "name": "United States"
        }, ...
      ],
      "success": "true"
    }

####==== Get Locations ====
/address/{countryID}/locations

Method: GET

    Response: 200, 
    {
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
      ],
      "success": "true"
    }

##Animal Endpoints

####==== Animals ====
/animal/animals

Method: GET

    Response: 200,
    {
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
        ],
        “success”: true
    }

####==== Breeds ====
/animal/{animalID}/breeds

Method: GET

    Response: 200,
    {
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
        ],
        “success”: true
    }


####==== Genders ====
/animal/genders

Method: GET

    Response: 200,
    {
        “genders”: [
            {
                “id”: 1,
                “name”: "Male"
            },
            {
                “id”: 2,
                “name”: "Female"
            }, ...
        ],
        “success”: true
    }