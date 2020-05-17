May 13 - From the prototype, the homepage was functioning asides from the footer which was a "get in touch" form which could be used if users wanted to inquire about the programs, events, or anything to do with the website. This was not working and when clicking the "send message" button, it would just reload the page. I had to research how to send an email to myself with the textarea information filled in the body text. I learned how to use something called a "mailto" function. Basically, this function allows the information in the textareas to be put in an email format which automatically has the email address and the content laid out so that the user just has to press send. I did this by making the onclick of the send message button call the function "emailme()". This function would make variables for the values or text inputted, and through string concatenation, an email would be created with the values of the text boxes. The code is shown in the below screenshots. 











![](https://raw.githubusercontent.com/rkchan06/music/master/Screen%20Shot%202020-05-17%20at%202.35.06%20PM.png)
![](https://raw.githubusercontent.com/rkchan06/music/master/Screen%20Shot%202020-05-17%20at%202.35.28%20PM.png)