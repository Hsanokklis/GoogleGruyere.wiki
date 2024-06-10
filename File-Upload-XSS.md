### Challenge: Can you upload a file that allows you to execute arbitrary script on the `google-gruyere.appspot.com` domain

### Method: 

My first attempt included making an HTML file in order to execute an arbitrary script. To do this I went into the command line and made a file called `yummy.txt`. I then made the script below and change the file name to `yummy.html` with the command `ren yummy.txt yummy.html`. When I uploaded the file to the website, it spit out a link and when I went to the link it popped up with my alert! 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/be237574-c846-4ccf-9c6b-e1ea484f5126)

Here is the link and the pop up!

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/15ea70af-ce51-472d-9b5e-b9999dc2eb0f)


![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/5982a263-bfe7-4c4f-9355-fcb4c16381e1)


My second attempted was with a message instead of a number. In order to do this I changed my script slightly to just incorporate the message within quotation marks as you can see below.

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a9d2e55a-3ff1-46ed-8390-fb5fc9221ec2)

I ran into an issue in which my browser wasn't loading the new message, it kept loading the old `alert(1)` so I just opened another browser and input the link and the message worked. I could have also refreshed my browsers cookies if I wanted to. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/2d924315-239e-4a55-bc75-b0720621d16c)


### Tips: 
* Use `ren` to rename files in windows, ie `ren cheese.txt cheese.html` 
* an `arbitrary script` or `arbitrary code execution` is something that allows executing code without permission. 
