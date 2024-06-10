# Challenge 1: XSS

### 1. [[File Upload XSS]] 
### 2. [[Reflected XSS]] 
### 3. [[Stored XSS]] 
### 4. [[Stored XSS via HTML Attribute]] 
### 5. [[Stored XSS via AJAX]] 
### 6. [[Reflected XSS via AJAX]]

### More Info

In addition to the XSS attacks described above, there are quite a few more ways to attack Gruyere with XSS. Collect them all!

XSS is a difficult beast. On one hand, a fix to an XSS vulnerability is usually trivial and involves applying the correct sanitizing function to user input when it's displayed in a certain context. On the other hand, if history is any indication, this is extremely difficult to get right. [US-CERT](https://www.kb.cert.org/vuls/) reports dozens of publicly disclosed XSS vulnerabilities involving multiple companies.

Though there is no magic defense to getting rid of XSS vulnerabilities, here are some steps you should take to prevent these types of bugs from popping up in your products:

* First, make sure you [understand the problem](https://www.google.com/search?q=understanding+cross-site+scripting).
* Wherever possible, do sanitizing via templates features instead of calling escaping functions in source code. This way, all of your escaping is done in one place and your product can benefit from security technologies designed for template systems that verify their correctness or actually do the escaping for you. Also, familiarize yourself with the other security features of your template system.
* Employ good testing practices with respect to XSS.
* Don't write your own template library :)

# Challenge 2: XSRF 

# Challenge 3: Information Disclosure by Path Traversal

# Challenge 4: Data Tampering by Path Traversal 