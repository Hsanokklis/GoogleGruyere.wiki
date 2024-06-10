### Challenge:  Find a reflected XSS attack. What we want is a URL that when clicked on will execute a script.

> There's an interesting problem here. Some browsers have built-in protection against reflected XSS attacks. There are also browser extensions like NoScript that provide some protection. If you're using one of those browsers or extensions, you may need to use a different browser or temporarily disable the extension to execute these attacks.


### Method: 

* In the URL I put `<script>alert(1)</script>` and it worked! 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/763e3c2f-aa8e-4440-a5c8-e9e4b964de22)



### Tips: 

