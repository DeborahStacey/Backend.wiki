##User Endpoints
####==== Register User ==== 

/user/register

Method: POST

    body:
    {
        "email": "myEmail@mail.com",
        "password": "Test123",
        "firstName": "Devin",
        "lastName": "Dagg"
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

