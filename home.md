# auther

## current situation

up until this point each and every one of the applications developed for personal use have had authentication at the core. this projects main goal is to factor out the authentication core code that complicates each of those applications. currently applications all have separate requirements for authentication. some need a first and last name while others just use a combined name, so this process will not be simple.

## justification

the motivation for developing this system is mainly to introduce simplicity into the process of developing a microservice that relies on authentication. from the *current situation* section, we can see the fragmentation the methodology currently used. to improve the current situation we will effectively remove the requirement of authentication from any other microservice's requirements and keep it all nice and tightly integrated within the auther microservice.  

## operation

the auther system will provide a simple web and api interface for user management, permissions management, api data management, and any other authentication related features. the vision is a single location to handle authentication similarly to active directory does for windows, but in a better way (hopefully). this system will be a unified dashboard that will allow any user to easily handle various tasks described below (such as user provisioning). this application will be build using Laravel and should have futureproof code structure so that modifications can easily be made. additionally it will be imperative that maintenance of this system after development is simple and follows framework and industry norms. 

## user classes

* **default**: this group of users will have very limited access to application, mainly just as a reference for their own account information. these users can change their personal information, view their provisioning, and access only personal information from the other features. there will be no access to oversight features, just personal features.
* **administrator**: this group of users has access to personal features (for modification of their own user) as well as oversight features (which allow for administration of users and their provisioning). 
* **super**: this user group has extra access to auther specifically to view debugging information and logs. 

## modes of operation

* **normal**: the normal mode will be for personal information access. in essence this is where each user can view their own information (such as name, address, email, & provisioning). users in the normal mode will be able to edit their names, address, and email however they will not access provisioning.
* **admin**: the admin mode will provide access to the management side of this application, provisioning, api management and more.

## use cases

### user management

#### case a: change personal information

**Brief Description**: this case describes how a *normal* user would access their personal information within auther and update said information. 

**Actors**: a normal user

**Preconditions**:

* the person who is attempting to change personal information already has an account login.
* the user has at least user provisioning within auther.

**Steps**:

1. login to auther
2. click on profile link/icon in a navigation bar
3. see a listing of personal information
4. click a button to edit the information.
5. provides new information
6. saves the personal information back to the system

**Postconditions**:

all of the new information provided will be stored back into the database for future use, the user will receive an email stating that there have been updates to personal information in auther. 

## purpose

* provide core authentication services to a variety of microservices that are connected throughout the system
* provide a simple rest api for management of user controls. this effectively will provide simple automation techniques using normal programming languages
  * provide flexibility of responses to ensure that applications with different data needs can easily be handled.
* setup provisioning services that work throughout the variety of microservices that are connected
* add a management portal for authentication services (including user management, roles and permissions management, api data management, and more)

## more

* [Specific Requirements](specific-requirements)