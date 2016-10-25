##User Endpoints

URL "cat.ddns.net/Backend/api.php"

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

