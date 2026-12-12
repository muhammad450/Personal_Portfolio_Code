# CS50 MAIL
#### Video Demo:  <https://youtu.be/RxxekvGP6e4>
#### Description:

# Introduction:
CS50 Mail is my final project for Harvard University's CS50x course. It is a web-based email application that I independently developed using Python, HTML and CSS.

By combining multiple HTML templates, a Python application (app.py) and a CSS stylesheet, I created a functional email platform that allows users to register, log in, compose, send, receive and manage emails.

# How it Works:
To run the application, navigate to the project directory in the terminal and execute:

cd project
flask run

Flask launches the application locally and provides a link that opens the website in a browser.

Users are first presented with login and registration pages. New users can create an account by entering an email address and password, then confirming their password. The application checks that the passwords match and that the account details meet the registration requirements. If something is incorrect, an error message is displayed.

Once registered, users are redirected to their account, where they can access their sent emails, inbox and other features.

# Main Features
Composing Emails - Users can compose emails by selecting the Compose button. This opens a form where they enter the sender, recipient, subject and message body. Emails can be sent to other registered users.

Inbox and Replies - Received emails appear in the Inbox. Users can open individual messages to read their contents and reply to the sender.

Sent Emails - The Sent section stores emails that users have previously sent, allowing them to revisit their correspondence.

Account Management - Users can log out and return later using their existing email address and password. Their accounts and stored email correspondence remain available when they log back in.



 // Place your settings in this file to overwrite default and user settings.
{
  "markdown.styles": ["Style.css"]
}

 # How I created it
HTML: I created the individual pages and forms using HTML, incorporating buttons and form actions for features such as composing, replying, accessing the inbox and viewing sent emails.

CSS: I used a stylesheet (style.css) to control the application's appearance, styling and layout.

Python and Flask: I developed app.py to implement the application's functionality, connect the different pages through templates and manage navigation and redirects.

An important part of development was integrating the individual subroutines I had written into one functioning application. I developed smaller components independently before connecting them, allowing each to serve a distinct purpose within the larger program.

 # Why I Chose CS50 MAIL
 I wanted to explore how an email platform could be built from the ground up rather than relying entirely on existing applications.

I find it particularly interesting that separate components of code can work together to enable communication. Having access to previous correspondence also allows users to revisit important information without relying on multiple applications.

Ultimately, CS50 Mail gave me an opportunity to turn what I had learned through CS50x into a functional application while developing a deeper appreciation for how different parts of a program interact.
