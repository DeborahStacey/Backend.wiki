#URL: [https://cat.ddns.net/Backend/api.php](https://cat.ddns.net/Backend/api.php)

##Table of Contents
1. [User Endpoints](#user-endpoints)
   1. [Register User](#-register-user-)
   2. [User Login](#-user-login-)
   3. [Check Authentication](#-check-authentication-)
   4. [Get User Info](#-get-user-info-)
   5. [Update Account](#-update-account-)
   6. [Change Password](#-change-password-)
   7. [User Logout](#-user-logout-)
2. [Pet Endpoints](#pet-endpoints)
   1. [Create Cat](#-create-cat-)
   2. [Create Pet](#-create-pet-)
   3. [Update Cat](#-update-cat-)
   4. [Update Pet](#-update-pet-)
   5. [Get Pets](#-get-pets-)
   6. [Get Pet (Cat)](#-get-pet-cat-)
   7. [Get Pet](#-get-pet-)
   8. [Get Shared Pets](#-get-shared-pets-)
   9. [Share Pet](#-share-pet-)
   10. [Remove Pet Share](#-remove-pet-share-)
3. [Fitcat Endpoints](#fitcat-endpoints)
   1. [Register Pet](#-fitcat-register-pet-)
   2. [De-Register Pet](#-fitcat-de-register-pet-)
   3. [Get Pets](#-fitcat-get-pets-)
   4. [Get Pet](#-fitcat-get-pet-)
   5. [Update Weight](#-fitcat-update-weight-)
   6. [Update Steps](#-fitcat-update-steps-)
   7. [Update Water](#-fitcat-update-water-)
   8. [Update Food](#-fitcat-update-food-)
4. [Practice Management Endpoints](#practice-management-endpoints)
   1. [Check Authentication](#-pm-check-authentication-)
   2. [Create Cat](#-pm-create-cat-)
   3. [Create Pet](#-pm-create-pet-)
   4. [Update Cat](#-pm-update-cat-)
   5. [Update Pet](#-pm-update-pet-)
5. [Admin Endpoints] (#-admin-endpoints-)
   1. [Get Users] (#-get-users-)
   2. [Get Specific User] (#-get-specific-user-)
6. [Location Endpoints](#location-endpoints)
   1. [Get Countries](#-get-countries-)
   2. [Get Locations](#-get-locations-)
7. [Animal Endpoints](#animal-endpoints)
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

####==== Check Authentication ====
/user/authenticate

Requires: User logged in

Method: GET

    Response: 200, 
    {
        "success": true
        "message": "Successfully authenticated"
    }

####==== Get User Info ====
/user/view

Requires: User logged in

Method: GET

    Response: 200,
    {
        "success": true,
        "userinfo": {
            "email": "fakeEmail@mymail.com",
            "firstname": "Devin",
            "lastname": "Dagg",
            "phonenumber": null,
            "street": "4567 Harvard Road",
            "city": "Guelph",
            "unit": " ",
            "locationid": 13,
            "postalcode": "N3F 6G2"
        }
    }

####==== Update Account ====
/user/update

Requires: User logged in

Method: PUT

    Body:
    {
        "password": "Test123",
        "phoneNumber": "5191239876",
        "address": {
            "street": "4567 Harvard Road",
            "unit": " ",
            "city": "Guelph",
            "postalCode": "N3F 6G2",
            "locationID": 13
        }
    }

    Response: 201, 
    {
        "success": true
    }

####==== Change Password ====
/user/changePassword

Requires: User logged in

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

####==== User Logout ====
/user/logout

Method: POST

    Response: 200, 
    {
        "success": true
    }

[Back to top](#)

##Pet Endpoints

####==== Create Cat ====
/pet/create

Requires: User logged in

Method: POST

    Body:
    {
        "name": "Fluffy",
        "animalTypeID": 1,
        "breed": 1,
        "gender": 1,
        "dateOfBirth": "2016-10-23",
        "weight": 15.2,
        "height": 5.12,
        "length": 13.56,
        "declawed": "true",
        "outdoor": "false",
        "fixed": "true"
    }


    Response: 201, 
    {
        "success": true
    }

####==== Create Pet ====
/pet/create

Requires: User logged in

Method: POST

    Body:
    {
        "name": "Chevy",
        "animalTypeID": 2,
        "breed": 12,
        "gender": 1,
        "dateOfBirth": "2016-10-23",
        "weight": 15.2,
        "height": 5.12,
        "length": 13.56
    }


    Response: 201, 
    {
        "success": true
    }

####==== Update Cat ====
/pet/update

Requires: User logged in

Method: PUT

    Body:
    {
        "petID": 1,
        [additional changes]
    }

    Note: Update is dynamic and can include any of the following in the body:
    
        "owner": "markymark@markmail.com" --This will change the owner of a pet based on the given owner email (note that only the current owner can set a new owner).
        "name": "Fluffy"
        "breed": 1
        "gender": 1
        "dateOfBirth": "2016-10-23"
        "weight": 15.2
        "height": 5.12
        "length": 13.56
        "declawed": "true"
        "outdoor": "false"
        "fixed": "true"
        "dateOfDeath": "2016-11-20"
        "reasonForDeath": "Old age"


    Response: 201, 
    {
        "success": true
    }

####==== Update Pet ====
/pet/update

Requires: User logged in

Method: PUT

    Body:
    {
        "petID": 1,
        [additional changes]
    }

    Note: Update is dynamic and can include any of the following in the body:
    
        "owner": "markymark@markmail.com" --This will change the owner of a pet based on the given owner email (note that only the current owner can set a new owner).
        "name": "Fluffy"
        "breed": 1
        "gender": 1
        "dateOfBirth": "2016-10-23"
        "weight": 15.2
        "height": 5.12
        "length": 13.56
        "dateOfDeath": "2016-11-20"
        "reasonForDeath": "Assumed dead, ran away"


    Response: 201, 
    {
        "success": true
    }


####==== Get Pets ====
/pet/pets

Requires: User logged in and pet(s)

Method: GET

    Response: 200, 
    {
        "success": true,
        "personal": [
            {
                "petid": 22,
                "name": "Zoe",
                "gender": 1,
                "breed":1,
                "firstname": "Devin",
                "lastname": "Dagg",
                "lastupdated": "2016-11-02"
            },
            {
                "petid": 23,
                "name": "BunBun",
                "gender": 2,
                "breed": 1,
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
                "breed":1,
                "firstname": "Bob",
                "lastname": "Builder",
                "access" : "read",
                "lastupdated": "2016-11-08"
            }, ...
        ]
    }

####==== Get Pet (Cat) ====
/pet/view/{petID}

Requires: User logged in and pet

Method: GET

    Response: 200, 
    {
        "success": true,
        "pet": {
            "name": "Zoe",
            "breed": 1,
            "gender": 1,
            "dateofbirth": "2016-10-23",
            "weight": "7.2",
            "height": "12.2",
            "length": "24.65",
            "declawed": true,
            "outdoor": true,
            "fixed": false
        }
    }

####==== Get Pet ====
/pet/view/{petID}

Requires: User logged in and pet

Method: GET

    Response: 200, 
    {
        "success": true,
        "pet": {
            "name": "Chevy",
            "breed": 12,
            "gender": 1,
            "dateofbirth": "2016-10-23",
            "weight": "7.2",
            "height": "12.2",
            "length": "24.65"
        }
    }

####==== Get Shared Pets ====
/pet/sharedPets

Requires: User logged in and pet(s)

Method: GET

    Response: 200, 
    {
        "success": true,
        "pets": [
            {
                "petID": 1,
                "name": "Fluffy"
                "shared": [
                    {
                        "email": "myEmail@mail.com",
                        "firstname": "Bobby",
                        "lastname": "Frankie",
                        "access": "read"
                    },
                    {
                        "email": "theMan@world.com",
                        "firstname": "Josh",
                        "lastname": "Gorp",
                        "access": "write"
                    }, ...
                ]
            },
            {
                "petID": 6,
                "name": "Chevy"
                "shared": [
                    {
                        "email": "mark@mail.com",
                        "firstname": "Mark",
                        "lastname": "FTW",
                        "access": "read"
                    },
                    {
                        "email": "ekim@sniw.ca",
                        "firstname": "Mike",
                        "lastname": "Wins",
                        "access": "read"
                    }, ...
                ]
            }, ...
        ]
    }

####==== Share Pet ====
/pet/accessibility

Requires: User logged in and pet(s)

Method: POST

    Body:
    {
        "email": "fakeEmail@mymail.com",
        "petID": 1,
        "access": "write"
    }

    Response: 201, 
    {
        "success": true
    }

####==== Remove Pet Share ====
/pet/accessibility

Requires: User logged in and pet(s)

Method: DELETE

    Body:
    {
        "email": "fakeEmail@mymail.com",
        "petID": 1
    }

    Response: 200, 
    {
        "success": true
    }

[Back to top](#)

##Fitcat Endpoints

####==== Fitcat Register Pet ====
/fitcat/register

Requires: User logged in

Method: POST

    Body:
    {
        "petID": 1
    }

    Response: 201, 
    {
        "success": true
    }

####==== Fitcat De-Register Pet ====
/fitcat/deregister

Requires: User logged in and registered pet

Method: POST

    Body:
    {
        "petID": 1
    }

    Response: 201, 
    {
        "success": true
    }

####==== Fitcat Get Pets ====
/fitcat/pets

Requires: User logged in and registered pet(s)

Method: GET

    Response: 200, 
    {
        "success": true,
        "personal": [
            {
                "petid": 1,
                "name": "Cat",
                "gender": 1,
                "breed": 1,
                "firstname": "Devin",
                "lastname": "Dagg",
                "lastupdated": "2016-11-12 22:41:04.673649"
            }, ...
        ],
        "shared": [
            {
                "petid": 2,
                "name": "Derped",
                "gender": 1,
                "breed": 1,
                "firstname": "Not",
                "lastname": "Cory",
                "access" : "read",
                "lastupdated": null
            }, ...
        ]
    }

####==== Fitcat Get Pet ====
/fitcat/view/{petID}

Requires: User logged in and registered pet

Method: GET

    Response: 200, 
    {
        "success": true,
        "pet": {
            "name": "Cat",
            "breed": 1,
            "gender": 1,
            "dateofbirth": "2016-10-23",
            "weight": "12.6",
            "height": "5.12",
            "length": "13.56",
            "declawed": false,
            "outdoor": false,
            "fixed": false,
            "lastupdated": "2016-11-12 22:41:04.673649"
        },
        "fitcat": [
            {
                "weight": "12.6",
                "steps": null,
                "waterconsumption": null,
                "foodconsumption": null,
                "foodbrand": null,
                "description": null,
                "name": null,
                "date": "2016-11-13"
            },
            {
                "weight": "12.6",
                "steps": 4562,
                "waterconsumption": "1.2",
                "foodconsumption": "1.2",
                "foodbrand": "meow mix",
                "description": " ",
                "name": "Finest Fish",
                "date": "2016-11-12"
            }, ...
        ]
    }

####==== Fitcat Update Weight ====
/fitcat/weight

Requires: User logged in and registered pet

Method: POST

    Body:
    {
        "petID": 1,
        "weight": 12.6,
        "date": "2016-11-12"
    }

    Response: 201, 
    {
        "success": true
    }

####==== Fitcat Update Steps ====
/fitcat/steps

Requires: User logged in and registered pet

Method: POST

    Body:
    {
        "petID": 1,
        "steps": 2153,
        "date": "2016-11-12"
    }

    Response: 201, 
    {
        "success": true
    }

####==== Fitcat Update Water ====
/fitcat/water

Requires: User logged in and registered pet

Method: POST

    Body:
    {
        "petID": 1,
        "amount": 1.2,
        "date": "2016-11-12"
    }

    Response: 201, 
    {
        "success": true
    }

####==== Fitcat Update Food ====
/fitcat/food

Requires: User logged in and registered pet

Method: POST

    Body:
    {
        "petID": 1,
        "brand": "Meow Mix",
        "amount": 1.2,
        "description": " ",
        "Finest Fish",
        "date": "2016-11-12"
    }

    Response: 201, 
    {
        "success": true
    }

[Back to top](#)

##Practice Management Endpoints

####==== PM Check Authentication ====
/PM/authenticated

Requires: User logged in and access to Practice Management

Method: GET

    Response: 200, 
    {
        "success": true
        "message": "Successfully authenticated"
    }

####==== PM Create Cat ====
/PM/create

Requires: User logged in and access to Practice Management

Method: POST

    Body:
    {
        "owner": "myEmail@mymail.com"
        "name": "Fluffy",
        "animalTypeID": 1,
        "breed": 1,
        "gender": 1,
        "dateOfBirth": "2016-10-23",
        "weight": 15.2,
        "height": 5.12,
        "length": 13.56,
        "declawed": "true",
        "outdoor": "false",
        "fixed": "true"
    }

    Response: 201, 
    {
        "success": true
    }

####==== PM Create Pet ====
/PM/create

Requires: User logged in and access to Practice Management

Method: POST

    Body:
    {
        "owner": "myEmail@mymail.com"
        "name": "Chevy",
        "animalTypeID": 2,
        "breed": 12,
        "gender": 1,
        "dateOfBirth": "2016-10-23",
        "weight": 15.2,
        "height": 5.12,
        "length": 13.56
    }

    Response: 201, 
    {
        "success": true
    }

####==== PM Update Cat ====
/pet/update

Requires: User logged in

Method: PUT

    Body:
    {
        "petID": 1,
        [additional changes]
    }

    Note: Update is dynamic and can include any of the following in the body:
    
        "owner": "markymark@markmail.com" --This will change the owner of a pet based on the given owner email
        "name": "Fluffy"
        "breed": 1
        "gender": 1
        "dateOfBirth": "2016-10-23"
        "weight": 15.2
        "height": 5.12
        "length": 13.56
        "declawed": "true"
        "outdoor": "false"
        "fixed": "true"
        "dateOfDeath": "2016-11-20"
        "reasonForDeath": "Old age"


    Response: 201, 
    {
        "success": true
    }

####==== PM Update Pet ====
/pet/update

Requires: User logged in

Method: PUT

    Body:
    {
        "petID": 1,
        [additional changes]
    }

    Note: Update is dynamic and can include any of the following in the body:
    
        "owner": "markymark@markmail.com" --This will change the owner of a pet based on the given owner email
        "name": "Fluffy"
        "breed": 1
        "gender": 1
        "dateOfBirth": "2016-10-23"
        "weight": 15.2
        "height": 5.12
        "length": 13.56
        "dateOfDeath": "2016-11-20"
        "reasonForDeath": "Assumed dead, ran away"


    Response: 201, 
    {
        "success": true
    }


[Back to top](#)

##Admin Endpoints

####==== Get Users ====
/user/search

Method: GET

    Response: 200, 
    {
        "success": true,
        "users": [
            {
                "userid": 13,
                "email": "markymark@markmail.com",
                "firstname": "mark",
                "lastname": "markson"
            },
            {
                "userid": 14,
                "email": "ilovecats@devin.com",
                "firstname": "Devon",
                "lastname": "Digg"
            },...
        ]
    }

####==== Get Specific User ====
/user/view/{userID}

Method: GET

    Response: 200, 
    {
        "success": true,
        "userinfo": {
            "email": "markymark@markmail.com",
            "firstname": "mark",
            "lastname": "markson",
            "phonenumber": null,
            "street": "222 fake street",
            "city": "guelph",
            "unit": " ",
            "locationid": 14,
            "postalcode": "N1G 3g9"
        }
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