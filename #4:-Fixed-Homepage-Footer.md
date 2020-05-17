May 13 - From the prototype, the homepage was functioning asides from the footer which was a "get in touch" form which could be used if users wanted to inquire about the programs, events, or anything to do with the website. This was not working and when clicking the "send message" button, it would just reload the page. I had to research how to send an email to myself with the textarea information filled in the body text. I learned how to use something called a "mailto" function. Basically, this function allows the information in the textareas to be put in an email format which automatically has the email address and the content laid out so that the user just has to press send. I did this by making the onclick of the send message button call the function "emailme()". This function would make variables for the values or text inputted, and through string concatenation, an email would be created with the values of the text boxes. The code is shown in the below screenshots. 

HTML Code:
![](https://raw.githubusercontent.com/rkchan06/music/master/Screen%20Shot%202020-05-17%20at%202.59.03%20PM.png)

JS Code:
![](https://raw.githubusercontent.com/rkchan06/music/master/Screen%20Shot%202020-05-17%20at%202.59.14%20PM.png)

One thing that should be noted in the string concatenation is that %OD%OA means a line break, mailto:email means the who the email is addressed to, and the text values in entry boxes/textareas are defined by the variables

Here are some screenshots of the actual code the website:
![](https://raw.githubusercontent.com/rkchan06/music/master/Screen%20Shot%202020-05-17%20at%202.35.06%20PM.png)

After clicking the send message button: 
![](https://raw.githubusercontent.com/rkchan06/music/master/Screen%20Shot%202020-05-17%20at%202.35.28%20PM.png)

Next steps: I want to make an error catching system in which if the values are not filled out in the text areas, the email will not be created and an alert will pop up which will say "mandatory fields not filled out".