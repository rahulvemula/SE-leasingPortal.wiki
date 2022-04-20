Welcome to the SE-leasingPortal wiki!
# Sprint 1 - Summary of tasks achieved

## Project - Overview

The idea is to provide a web-application to lease out the apartments where customers can find a suitable room to sign a lease and manage their lease.

## UI Demo
[Link to video](https://www.youtube.com/watch?v=g1fCuswK1mo)

## Backend Demo
[Link to video](https://www.youtube.com/watch?v=f7cEDfhIKnI)

## Useful links of the project
- [Easy-Lease Repo Link](https://github.com/rahulvemula/SE-leasingPortal) 
- [Discussions link on git](https://github.com/rahulvemula/SE-leasingPortal/discussions)
- [Actions link on git](https://github.com/rahulvemula/SE-leasingPortal/actions)
- [Sprint 1 User stories progress board link](https://github.com/rahulvemula/SE-leasingPortal/projects/1)
- [All user stories link](https://github.com/rahulvemula/SE-leasingPortal/issues)

## UI Tasks achieved - (React js)
- Performed the initial setup required for the frontend
- Added home page to show all available societies
- Added listings page to show houses available at a particular society
- Provision to show a dummy lease confirmation for now
- Provision to show the listings of properties available

## Backend Tasks achieved - (Go-lang)
- Created API's for Lease CRUD operations
- Created API's for User Registration CRUD operations
- Created API's for Apartment CRUD operations
- Created API'S for Listing Lease CRUD operations

## Api documentation of backend services
### A collapsible section with markdown
<details>
  <summary>User API</summary>
  
  ### GET
  - [http://localhost:9010/user/ ](http://localhost:9010/user/)
   ### GET USER BY EMAIL
  - [http://localhost:9010/user/{email}](http://localhost:9010/user/{email})
  ### POST
  - [http://localhost:9010/user/](http://localhost:9010/user/)
  * Payload
  ``` json
   {
      "name":"vamsi",
      "email":"vbethamsetty@ufl.edu",
      "password": "vamsi"
   }
   ```
  ### PUT
  - [http://localhost:9010/user/](http://localhost:9010/user/)
  * Payload
  ``` json
   {
      "name":"vamsi",
      "email":"vbethamsetty@ufl.edu",
      "password": "vamsi"
   }
   ```
  ### DELETE
  - [http://localhost:9010/user/{id}](http://localhost:9010/user/{id})
</details>
<details>
  <summary>Lease API</summary>
  
  ### GET
  - [http://localhost:9010/lease/ ](http://localhost:9010/lease/)
  ### POST
  - [http://localhost:9010/lease/](http://localhost:9010/lease/)
  * Payload
  ``` json
    {
        "listingId":1,
        "userId":"1",
        "leaseStartDate": "28 Jan",
        "leaseEndDate" : "14 Feb"
    }
   ```
  ### PUT
  - [http://localhost:9010/lease/{leaseId}](http://localhost:9010/)
  * Payload
  ``` json
   {
        "listingId":1,
        "userId":"1",
        "leaseStartDate": "28 Jan",
        "leaseEndDate" : "14 Feb"
    }
   ```
  ### DELETE
  - [http://localhost:9010/lease/{id}](http://localhost:9010/lease/{leaseId})
</details>
<details>
  <summary>Apartment API</summary>
  
  ### GET
  - [http://localhost:9010/apartment/ ](http://localhost:9010/apartment/)
  ### POST
  - [http://localhost:9010/apartment/](http://localhost:9010/apartment/)
  * Payload
  ``` json
    {
        "name":"",
        "address":"3800 SW",
        "amenities": "counter top, new appliances"
    }
   ```
  ### PUT
  - [http://localhost:9010/apartment/{apartmentId}](http://localhost:9010/)
  * Payload
  ``` json
   {
        "name":"",
        "address":"3800 SW",
        "amenities": "counter top, new appliances"
    }
   ```
  ### DELETE
  - [http://localhost:9010/apartment/{id}](http://localhost:9010/apartment/{apartmentId})
</details>
<details>
  <summary>Listing API</summary>
  
  ### GET
  - [http://localhost:9010/listing/ ](http://localhost:9010/listing/)
  ### POST
  - [http://localhost:9010/listing/](http://localhost:9010/listing/)
  * Payload
  ``` json
    {
        "listingType":"bedroom",
        "houseType":"1",
        "rent": 500,
        "userId": 1,
        "isleased": true
    }
   ```
  ### PUT
  - [http://localhost:9010/listing/{listingId}](http://localhost:9010/)
  * Payload
  ``` json
   {
        "listingType":"bedroom",
        "houseType":"1",
        "rent": 500,
        "userId": 1,
        "isleased": true
    }
   ```
  ### DELETE
  - [http://localhost:9010/listing/{id}](http://localhost:9010/listing/{listingId})
</details>


# Sprint 2 - Summary of tasks achieved

## UI Tasks achieved
- Integrated user api to register a user
- Integrated api to validate user details
- Created register page
- Created login lage
- Create my account page to display user details
- Wrote automation tests using cypress to test registration and login
- Wrote unit tests using jest to test registration and login

## Backend Tasks achieved
- Go lang Unit tests for User rest apis
- Go lang Unit tests for Listing rest apis
- Go lang Unit tests for Lease rest apis
- Go lang Unit tests for Apartment rest apis
- Added CORS policy in backend to allow cross origin requests
- Modified the endpoints to better api names
- Documented the new heroku rest api's
- Deployed our application in heroku so that everyone in the team can test our application

## Useful links of the project
- [Easy-Lease Repo Link](https://github.com/rahulvemula/SE-leasingPortal) 
- [Discussions link on git](https://github.com/rahulvemula/SE-leasingPortal/discussions)
- [Actions link on git](https://github.com/rahulvemula/SE-leasingPortal/actions)
- [Sprint 2 User stories progress board link](https://github.com/rahulvemula/SE-leasingPortal/projects/2)
- [All user stories link](https://github.com/rahulvemula/SE-leasingPortal/issues)


## UI Demo
[Link to video](https://www.youtube.com/watch?v=g1fCuswK1mo)

## Backend Demo
[Link to video](https://www.youtube.com/watch?v=71Yq5YIdw_A)

## Screenshots for unit tests

#### Go lang unit tests
![Alt text](Screenshots/GoLangUnitTests.png?raw=true "Title")

## Api documentation of backend services
### A collapsible section with markdown
<details>
  <summary>User API</summary>
  
  ### GET ALL USERS
  - [http://murmuring-earth-87031.herokuapp.com/users ](http://murmuring-earth-87031.herokuapp.com/users)
  ### GET USER BY EMAIL
  - [http://murmuring-earth-87031.herokuapp.com/users/{email}](http://murmuring-earth-87031.herokuapp.com/users/{email})
  ### CREATE A USER
  - [http://murmuring-earth-87031.herokuapp.com/users](http://murmuring-earth-87031.herokuapp.com/users)
  * Payload
  ``` json
   {
      "name":"vamsi",
      "email":"vbethamsetty@ufl.edu",
      "password": "vamsi"
   }
   ```
  ### UPDATE AN USER
  - [http://murmuring-earth-87031.herokuapp.com/users/{userId}](http://murmuring-earth-87031.herokuapp.com/users/{userId})
  * Payload
  ``` json
   {
      "name":"vamsi",
      "email":"vbethamsetty@ufl.edu",
      "password": "vamsi"
   }
   ```
  ### DELETE AN USER
  - [http://murmuring-earth-87031.herokuapp.com/users/{id}](http://murmuring-earth-87031.herokuapp.com/users/{id})
</details>
<details>
  <summary>Lease API</summary>
  
  ### GET  ALL LEASES
  - [http://murmuring-earth-87031.herokuapp.com/leases ](http://murmuring-earth-87031.herokuapp.com/leases)
  ### CREATE A LEASE
  - [http://murmuring-earth-87031.herokuapp.com/leases](http://murmuring-earth-87031.herokuapp.com/leases)
  * Payload
  ``` json
    {
        "listingId":1,
        "userId":"1",
        "leaseStartDate": "28 Jan",
        "leaseEndDate" : "14 Feb"
    }
   ```
  ### UPDATE A LEASE
  - [http://murmuring-earth-87031.herokuapp.com/leases/{leaseId}](http://murmuring-earth-87031.herokuapp.com/leases/{leaseId})
  * Payload
  ``` json
   {
        "listingId":1,
        "userId":"1",
        "leaseStartDate": "28 Jan",
        "leaseEndDate" : "14 Feb"
    }
   ```
  ### DELETE A LEASE
  - [http://murmuring-earth-87031.herokuapp.com/leases/{leaseId}](http://murmuring-earth-87031.herokuapp.com/leases/{leaseId})
</details>
<details>
  <summary>Apartment API</summary>
  
  ### GET ALL APARTMENTS
  - [http://murmuring-earth-87031.herokuapp.com/apartments ](http://murmuring-earth-87031.herokuapp.com/apartments)
  ### CREATE AN APARTMENT
  - [http://murmuring-earth-87031.herokuapp.com/apartments](http://murmuring-earth-87031.herokuapp.com/apartments)
  * Payload
  ``` json
    {
        "name":"",
        "address":"3800 SW",
        "amenities": "counter top, new appliances"
    }
   ```
  ### UPDATE AN APARTMENT
  - [http://murmuring-earth-87031.herokuapp.com/apartments/{apartmentId}](http://murmuring-earth-87031.herokuapp.com/apartments/{apartmentId})
  * Payload
  ``` json
   {
        "name":"",
        "address":"3800 SW",
        "amenities": "counter top, new appliances"
    }
   ```
  ### DELETE AN APARTNMENT
  - [http://murmuring-earth-87031.herokuapp.com/apartments/{apartmentId}](http://murmuring-earth-87031.herokuapp.com/apartments/{apartmentId})
</details>
<details>
  <summary>Listing API</summary>
  
  ### GET ALL LISTINGS
  - [http://murmuring-earth-87031.herokuapp.com/listings ](http://murmuring-earth-87031.herokuapp.com/listings)
  ### CREATE A LISTING
  - [http://murmuring-earth-87031.herokuapp.com/listings](http://murmuring-earth-87031.herokuapp.com/listings)
  * Payload
  ``` json
    {
        "listingType":"bedroom",
        "houseType":"1",
        "rent": 500,
        "userId": 1,
        "isleased": true
    }
   ```
  ### UPDATE A LISTING
  - [http://murmuring-earth-87031.herokuapp.com/listings/{listingId}](http://murmuring-earth-87031.herokuapp.com/listings/{listingId})
  * Payload
  ``` json
   {
        "listingType":"bedroom",
        "houseType":"1",
        "rent": 500,
        "userId": 1,
        "isleased": true
    }
   ```
  ### DELETE A LISTING
  - [http://murmuring-earth-87031.herokuapp.com/listings/{listingId}](http://murmuring-earth-87031.herokuapp.com/listing/{listingId})
</details>

# Sprint 3 - Summary of tasks achieved

## UI Tasks achieved
- Added a property page for a user to be able to enter deatils and sign a lease
- Added route from listings page to property page to redirect when a particular property is selected
- Added a lease confirmation page to show lease details
- Added a feature to let user download lease document
- Added more unit tests and cypress tests
- Fixed failing unit tests

## Backend Tasks achieved
- Added JWT authrorization
- Integrated our Amazon S3 in our project to support block storage of images
- Included CRUD rest api's for the Society structure
- Added Unit tests for the Crud operations of Society class
- Included CRUD rest api's for the Complaint structure
- Added Unit tests for the Crud operations of Complaint class
- Setting up our project in Heroku to support CI/CD(in progress)


## Useful links of the project
- [Easy-Lease Repo Link](https://github.com/rahulvemula/SE-leasingPortal) 
- [Discussions link on git](https://github.com/rahulvemula/SE-leasingPortal/discussions)
- [Actions link on git](https://github.com/rahulvemula/SE-leasingPortal/actions)
- [Sprint 3 User stories progress board link](https://github.com/rahulvemula/SE-leasingPortal/projects/3)
- [All user stories link](https://github.com/rahulvemula/SE-leasingPortal/issues)


## Sprint 3 Demo UI
[Link to video](https://youtu.be/1P5J-h7Prhs)

## Sprint 3 Demo backend
[Link to video](https://www.youtube.com/watch?v=VbkglHKMGxI)

## Cypress automation tests Demo
[Link to video](https://youtu.be/uM3tJRtxgXo)



## Screenshots for unit tests

#### UI Components tests
![](Screenshots/ComponentsUnitTestsSprint3.png)

#### Go lang unit tests(with complaints and society tests added)
![Alt text](Screenshots/GoLangUnitTestsSprint3.png?raw=true "Title")

# Sprint 4 - Summary of tasks achieved and Bonus

## Description of application
The application leasingPortal is a web application developed using react Js and goLang, which lets customers explore different available housing options and lease one of them.
The functionalities our application provides are as follows:

- **Register:** For first-timers, the app provides a UI, takes in the user name, email, and password, and creates an account.
- **Login:**  Once the users are registered, they can log in using email and password. The details are validated using login API.
- **Property Listing:** Every client, irrespective of registration can browse through all available properties in a given city
- **Housing Listing:** For a given property, the application lists various types of housing options
- **Lease:** 
  - Signing the lease: Once a house is selected, the customer can lease it by providing all required details and accepting the given terms and conditions.
  - Lease Document: Once the lease is confirmed, a lease document is generated, which can be downloaded in a PDF form
- **Support:** 
  A client can register a complaint with the property from the support page
- **About Us:** 
  Our application also has an About page which tell users about the people responsible.
  
  
## Group Members
SNO | Name                          | Github username| Type of development|
--- | -------------                 |:-------------: | :------------------:
1   | Vamsi Viswanath Bethamsetty   | vamsibvv       | Backend (Go lang)  |
2   | Rahul Vemula                  | rahulvemula    | Frontend(React)    |
3   | Lahari Barad                  | lbarad         | Frontend(React)    |
4   | Mitul Mandaliya               | mitulmandaliya | Backend (Go lang)  |


## UI Tasks achieved
- Deployed the app to github pages
- Added a support page to let users register a complaint
- Added a terms and conditions page, with out accepting these, a lease can not be signed
- Added lease details to redux store to be able to share between components
- Added cypress tests for support page and terms and conditions page
- Added component tests for new components
- Bug fixes


## Backend Tasks achieved

- Added Swagger documentation for login apis
- Added Swagger documentation for lease apis
- Added Swagger documentation for listing apis
- Added Swagger documentation for apartment apis
- Added Swagger documentation for society apis
- UNIT tests written for society and listing apis
- Deployed services to remote server in HEROKU
- Integrated CICD to heroku with our current git repo
- Documented all remote server apis

## Link to Sprint-4 board
[https://github.com/rahulvemula/SE-leasingPortal/projects/5](https://github.com/rahulvemula/SE-leasingPortal/projects/5)
## BONUS
- Deployed App Url: [https://rahulvemula.github.io/SE-leasingPortal/](https://rahulvemula.github.io/SE-leasingPortal/)
### Bonus Details
- Deployed the app UI to remote server using git hub pages
- Deployed the app backend services to remote server using heroku apis.  
- Backendservies-domain: [https://murmuring-earth-87031.herokuapp.com/](https://murmuring-earth-87031.herokuapp.com/)
- [Remote-apis-documentation-link](#api-documentation-of-backend-services)         

## Useful links of the project

- [Easy-Lease Repo Link](https://github.com/rahulvemula/SE-leasingPortal)
- [Discussions link on git](https://github.com/rahulvemula/SE-leasingPortal/discussions)
- [Actions link on git](https://github.com/rahulvemula/SE-leasingPortal/actions)
- [Sprint 4 User stories progress board link](https://github.com/rahulvemula/SE-leasingPortal/projects/5)
- [All user stories link](https://github.com/rahulvemula/SE-leasingPortal/issues)

## Sprint 4 UI Demo
![UI Demo](Screenshots/Sprint4UIDemo.gif?raw=true "UI demo")

## Backend Demo video(swagger)
![Alt text](Screenshots/SwaggerDocForBackend.gif?raw=true "Backend demo swagger")

## Backend GoLang unit tests demo
![Alt text](Screenshots/BackendUnitTests.gif?raw=true "Back end Unit tests")

## Cypress automation tests Demo
![cypress](Screenshots/finalCypressTests.gif?raw=true)

## Screenshots for unit tests
![Alt text](Screenshots/component-tests.png?raw=true "UI Component tests")

## Go lang unit tests
![Alt text](Screenshots/GoLangUnitTestsSpring4.png?raw=true "Back end Unit tests")

## Api documentation of backend services

### A collapsible section with markdown

<details>
  <summary>User API</summary>
  
  ### GET ALL USERS
  - [http://murmuring-earth-87031.herokuapp.com/users ](http://murmuring-earth-87031.herokuapp.com/users)
  ### GET USER BY EMAIL
  - [http://murmuring-earth-87031.herokuapp.com/users/{email}](http://murmuring-earth-87031.herokuapp.com/users/{email})
  ### CREATE A USER
  - [http://murmuring-earth-87031.herokuapp.com/users](http://murmuring-earth-87031.herokuapp.com/users)
  * Payload
  ``` json
   {
      "name":"vamsi",
      "email":"vbethamsetty@ufl.edu",
      "password": "vamsi"
   }
   ```
  ### UPDATE AN USER
  - [http://murmuring-earth-87031.herokuapp.com/users/{userId}](http://murmuring-earth-87031.herokuapp.com/users/{userId})
  * Payload
  ``` json
   {
      "name":"vamsi",
      "email":"vbethamsetty@ufl.edu",
      "password": "vamsi"
   }
   ```
  ### DELETE AN USER
  - [http://murmuring-earth-87031.herokuapp.com/users/{id}](http://murmuring-earth-87031.herokuapp.com/users/{id})
</details>
<details>
  <summary>Lease API</summary>
  
  ### GET  ALL LEASES
  - [http://murmuring-earth-87031.herokuapp.com/leases ](http://murmuring-earth-87031.herokuapp.com/leases)
  ### CREATE A LEASE
  - [http://murmuring-earth-87031.herokuapp.com/leases](http://murmuring-earth-87031.herokuapp.com/leases)
  * Payload
  ``` json
    {
        "listingId":1,
        "userId":"1",
        "leaseStartDate": "28 Jan",
        "leaseEndDate" : "14 Feb"
    }
   ```
  ### UPDATE A LEASE
  - [http://murmuring-earth-87031.herokuapp.com/leases/{leaseId}](http://murmuring-earth-87031.herokuapp.com/leases/{leaseId})
  * Payload
  ``` json
   {
        "listingId":1,
        "userId":"1",
        "leaseStartDate": "28 Jan",
        "leaseEndDate" : "14 Feb"
    }
   ```
  ### DELETE A LEASE
  - [http://murmuring-earth-87031.herokuapp.com/leases/{leaseId}](http://murmuring-earth-87031.herokuapp.com/leases/{leaseId})
</details>
<details>
  <summary>Apartment API</summary>
  
  ### GET ALL APARTMENTS
  - [http://murmuring-earth-87031.herokuapp.com/apartments ](http://murmuring-earth-87031.herokuapp.com/apartments)
  ### CREATE AN APARTMENT
  - [http://murmuring-earth-87031.herokuapp.com/apartments](http://murmuring-earth-87031.herokuapp.com/apartments)
  * Payload
  ``` json
    {
        "name":"",
        "address":"3800 SW",
        "amenities": "counter top, new appliances"
    }
   ```
  ### UPDATE AN APARTMENT
  - [http://murmuring-earth-87031.herokuapp.com/apartments/{apartmentId}](http://murmuring-earth-87031.herokuapp.com/apartments/{apartmentId})
  * Payload
  ``` json
   {
        "name":"",
        "address":"3800 SW",
        "amenities": "counter top, new appliances"
    }
   ```
  ### DELETE AN APARTNMENT
  - [http://murmuring-earth-87031.herokuapp.com/apartments/{apartmentId}](http://murmuring-earth-87031.herokuapp.com/apartments/{apartmentId})
</details>
<details>
  <summary>Listing API</summary>
  
  ### GET ALL LISTINGS
  - [http://murmuring-earth-87031.herokuapp.com/listings ](http://murmuring-earth-87031.herokuapp.com/listings)
  ### CREATE A LISTING
  - [http://murmuring-earth-87031.herokuapp.com/listings](http://murmuring-earth-87031.herokuapp.com/listings)
  * Payload
  ``` json
    {
        "listingType":"bedroom",
        "houseType":"1",
        "rent": 500,
        "userId": 1,
        "isleased": true
    }
   ```
  ### UPDATE A LISTING
  - [http://murmuring-earth-87031.herokuapp.com/listings/{listingId}](http://murmuring-earth-87031.herokuapp.com/listings/{listingId})
  * Payload
  ``` json
   {
        "listingType":"bedroom",
        "houseType":"1",
        "rent": 500,
        "userId": 1,
        "isleased": true
    }
   ```
  ### DELETE A LISTING
  - [http://murmuring-earth-87031.herokuapp.com/listings/{listingId}](http://murmuring-earth-87031.herokuapp.com/listing/{listingId})
</details>