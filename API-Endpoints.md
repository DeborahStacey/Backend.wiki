###==== Error Responses ====

    Response: 400, 
    {
        "success": false,
        "message": "Incorrect syntax regarding {field name}." 
    }

    Response: 401,
    {
        "success": false, 
        "message": "User needs to log in to view {page name}."
    }

    Response: 403,
    {
        "success": false, 
        "message": "User not authorized to view {page name}."
    }

    Response: 404,
    {
        "success": false, 
        "message": "Page not found."
    }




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

