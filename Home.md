# Welcome to the my Google Gruyere wiki!

> ## $Aknowledgement$
> 
> _Google Gruyere is a vulnerable website, with the purpose of being broken. It is a safe environment for those who want to practice hacking methods to learn and experiment. The purpose of this wiki is to document the methods used to parse the challenges of the Google Gruyere Website. Replicating of these methods on actual websites may cause you to pay a fine or go to jail._

## Links

_Make sure you read everything in [Lab Information](https://github.com/Hsanokklis/GoogleGruyere/wiki/Home/_edit#lab-information) on the site or below before you start!_ 

### [Lab Infromation Here](https://google-gruyere.appspot.com/#0__hackers)

### [Start the Lab here](https://google-gruyere.appspot.com/start)

### View my challenge page here

## Lab Information

When traversing through these challeneges there are a few methods that you will need to know. 
 * **Black box hacking** 
   * finding security bugs by experimenting with the application and manipulating input fields and URL parameters, trying to cause application errors, and looking at the HTTP requests and responses to guess server behavior. 
     * You do not have access to the source code, although understanding how to view source and being able to view http headers (as you can in Chrome or LiveHTTPHeaders for Firefox) is valuable

 * **White-box hacking** 
   * you have access to the source code and can use automated or manual analysis to identify bugs

## **About the code** 

[here is the code](https://google-gruyere.appspot.com/code/?gruyere.py)

* `gruyere.py` is the main Gruyere web server 
* `data.py` stores the default data in the database (there is an admin account and 2 default users) 
* `gtl.py` is the Gruyere template language 
* `sanitize.py` is the Gruyere module used for sanitizing HTML to protect the application from security holes
* `resources/..` holds all template files, images, CSS, etc. 

## **Features and Technologies** 
* HTML in Snippets: Users can include a limited subset of HTML in their snippets.
* File upload: Users can upload files to the server, e.g., to include pictures in their snippets.
* Web administration: System administrators can manage the system using a web interface.
* New accounts: Users can create their own accounts.
* Template language: Gruyere Template Language(GTL) is a new language that makes writing web pages easy as the templates connect directly to the database. Documentation for GTL can be found in [gruyere/gtl.py](https://google-gruyere.appspot.com/code/?gtl.py).
* AJAX: Gruyere uses AJAX to implement refresh on the home and snippets page. You should ignore the AJAX parts of Gruyere except for the challenges that specifically tell you to focus on AJAX.


## **Get to know the features of the site** 

* View another's users snippets by following the "All snippets" link on the main page and check out what they have their homepage set to 
* Sign up for an account yourself 
* Fill in account profile 
* Create a snippet 
* Upload a file to your account
