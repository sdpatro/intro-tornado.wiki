# intro-tornado
This repository aims to set up a very basic login app using **tornado** web server and **MySQL**.

## Setting Up Stuff
First thing, is most certainly, getting tornado. The version of tornado used in this repo is **4.2**.
```
$ pip install --user tornado
```
The MySQL wrapper around tornado, **torndb** has to be added explicitly.
```
$ pip install --user torndb
```
You will be prompted to add several pre-requisite repositories before that, so make sure you have them.
Finally, we have to get the MySQL server running. There is a nifty guide here for doing that: https://help.ubuntu.com/12.04/serverguide/mysql.html
Assuming you are running Ubuntu.

## Getting the tornado server up and running
Our first task is to get up the tornado server running, so let's start coding.

In your root project directory, make a **MainHandler.py** file and add the following:
```
__author__ = 'sdpatro'
from tornado.ioloop import IOLoop
from tornado.web import RequestHandler, Application, url
from tornado.httpserver import HTTPServer

from signup import SignUpHandler
from login import LoginHandler
from DB import DBHandler
from landing import LandingHandler

import random

class BaseHandler(RequestHandler):
    def get_current_user(self):
        return self.get_secure_cookie("user")

class MainHandler(BaseHandler):
    def get(self):
        if self.current_user:
            self.redirect("landing")
            return
        self.write('<h1>Welcome</h1> <br/> Sign up <a href="%s">here</a> and log in <a href="%s">here</a>' % (
            self.reverse_url("signup"),
            self.reverse_url("login")))

if __name__ == "__main__":
    app = Application([
        url(r"/", MainHandler),
        url(r"/signup", SignUpHandler.SignUpHandler, name="signup"),
        url(r"/login", LoginHandler.LoginHandler, name="login"),
        url(r"/landing", LandingHandler.LandingHandler, name="landing"),
        url(r"/db", DBHandler.DBHandler, name="db")], cookie_secret=str(random.randrange(0, 10000000)))


    server = HTTPServer(app, xheaders=True)
    server.bind(8888)
    server.start(0)
    IOLoop.current().start()
```
The first import statements, as its evident, are to import the required libraries.
The second import statements are to get the respective handler files which we will be adding later on.
**BaseHandler** returns the secret cookie that defines which user has to be logged in automatically.
The class **MainHandler** is responsible for handling requests that are sent at our root directory i.e. if I open up my browser and directly go to **http://localhost:8888**, my requests will be properly taken care of by the **MainHandler**.
How do we set the rules that which URL's requests are handled by which handler? We will worry about that later.
Going further, we see that if there is a current user, he gets redirected to **landing**, we will set up the landing page later.
If not, however, we will simply write our welcome/hello stuff and provide two URLs to redirect the person to signup and login.
The last part checks that if it is running under the name of **"main"**, we start the server. The code is fairly straightforward, and the mapping of the URLs to their respective handlers is done by passing them as parameters to the **Application** constructor. 
First you supply the **URL** (r/ means root),  the **handler file**, which is basically a .py file like the one we are working on right now, and the **name** associated with it. There's **cookie_secret** also which takes random integer and stores it as a cookie.

Next, we move on to the other handlers. Let's do **signup** first by creating a .py file in **root/signup/**.

```
__author__ = 'sdpatro'
from tornado.web import RequestHandler


class SignUpHandler(RequestHandler):
    def get(self):
        self.render("SignUp.html", title="Sign up")

    def post(self):
        self.set_header("Content-Type", "text/plain")
        self.write("You wrote " + self.reverse_url("db"))
```
Fairly simple, when we navigate to **r/signup** we are shown the **SignUp.html** page. So we have to make a **SignUp.html** and put these as the contents: 
```
<!DOCTYPE html>
<html>
<head lang="en">
    <meta charset="UTF-8">
    <title></title>
</head>
<body>
    <h2>New user sign-up</h2>
    <form action="/db" method="post">
        Name:<br>
        <input type="text" name="name">
        <br>
        Email address:<br>
        <input type="text" name="emailid">
        <br>
        Username:<br>
        <input type="text" name="username">
        <br>
        Password:<br>
        <input type="password" name="password">
        <br><br>
        <input type="submit" value="Submit">
    </form>
    <br>
</body>
</html>
````
It's a simple form, but it posts its contents to **/db** which means to the **DBHandler**. Let's start working on it now by making another folder **/DB** in the root directory and putting a .py file in there under the name of **DBHandler.py**.

```
__author__ = 'sdpatro'
from tornado.web import RequestHandler
import torndb


class DBHandler(RequestHandler):
    def get(self):
        self.write("Database")

    def post(self):

        fullName = self.get_body_argument("name")
        userName = self.get_body_argument("username")
        password = self.get_body_argument("password")
        emailID = self.get_body_argument("emailid")
        db = torndb.Connection("localhost", "testdb", "root", "root")
        queryResult = db.query("SELECT userName FROM clients WHERE userName=\"" + userName + "\";")

        if len(queryResult) > 0:
            self.write("User already exists, <a href=%s>try again.</a>" % "/signup")
        else:
            try:
                db.insert("INSERT INTO clients VALUES(\"" + fullName + "\",\"" + userName + "\",\"" + password + "\",\"" + emailID+"\");")
                self.write("Account made, go to <a href=%s>login.</a>" % "/login")
            except:
                self.write("Something occurred, <a href=%s>try again.</a>" % "/signup")
```
Remember to import **torndb**.
There's a whole lot going on here. But starting at the *post(self)* (which means how it is supposed to handle POST requests), we see that we get arguments of **name**, **password**, **emailId**, which are nothing but the input fields we passed from **SignUp.html** to **/db**. 
Then comes the MySQL part. We need to have a database **testdb** and insert tables of **clients(fullName VARCHAR(50), userName VARCHAR(40), password VARCHAR(50), emailId VARCHAR(50))** and **products(pid INT(10), pname VARCHAR(50), userName VARCHAR(50))** first. You can do it via the terminal or using **MySQL-Workbench**. Please make sure the username and password for the database are **root** and **root** respectively. If not, you can pass your own username and password as credentials in the call to **torndb.Connection**.
The process works as follows:
* Establish the connection and get **db**.
* Get the query result by **db.query()**ing our SQL query. (You can do a ** print queryresult ** to see how does it look like)
* If I get a row with the same name as provided, the user already exists.
* Else, I insert his details as a new user. 
* If something goes wrong, we display the error message.  
We are done with the inserting a new user in the database part. Let's log him in.

Make a new folder named **/login** in root. Then we make two files **LoginHandler.py** and **Login.html** in it. These are the contents of **LoginHandler.py**:
```
__author__ = 'sdpatro'
from tornado.web import RequestHandler
import torndb


class LoginHandler(RequestHandler):
    def get(self):
        self.render("Login.html", title="Log in")

    def post(self):
        userName = self.get_body_argument("username")
        password = self.get_body_argument("password")
        db = torndb.Connection("localhost",  Login using **sdpatro** or **johndoe** as user and see it work."testdb", "root", "root")
        queryResult = db.query("SELECT userName,password FROM clients WHERE userName=\"" + userName + "\";")

        if len(queryResult) == 0:
            self.write("No such username, <a href=%s>try again.</a>" % "/login")
        else:
            for user in queryResult:
                if user.password != password:
                    self.write("Wrong password, <a href=%s>try again.</a>" % "/login")
                else:
                    self.set_secure_cookie("user", self.get_argument("username"))
                    self.redirect(self.reverse_url("landing"))
```
Pretty much similar to **/signup**, only differences being that we searching for an existing user, matching his password, and if all goes well, set a **secure cookie** to keep track of his login session and redirect him to **/landing**.

This is our final part, make a folder **/landing** in root and add files **landing.html** and **LandingHandler.py**.
**LandingHandler.py** looks like this.

```
__author__ = 'sdpatro'
from tornado.web import RequestHandler, Application, url
import torndb

class LandingHandler(RequestHandler):
    def get(self):
        name = self.get_secure_cookie("user")
        db = torndb.Connection("localhost", "testdb", "root", "root")
        queryResult = db.query("SELECT * FROM products WHERE userName=\"" + str(name) + "\";")
        print(queryResult)
        self.render("landing.html", title="Logged in.", items=queryResult)

    def post(self):
        pass
```
Simple as that, it gets the name of the user from the secure cookie and queries it in our database and gets the products enlisted with him. Please note that since we haven't added any related products in our table, so we can try to make them look like this.
```
mysql> SELECT * FROM clients;
+----------------+-----------+-----------+----------------------------+
| fullName       | userName  | password  | emailid                    |
+----------------+-----------+-----------+----------------------------+
| Sidharth Patro | sdpatro   | asd       | sidharth.patro@outlook.com |
| John Doe       | johndoe   | asdasd    | johndoe@gmail.com          |
| Will           | willsmith | asdasdasd | will.smith@gmail.com       |
+----------------+-----------+-----------+----------------------------+
mysql> SELECT * from products;
+-------+------------+----------+
| pid   | pname      | userName |
+-------+------------+----------+
| 10100 | SOFT_WIND  | sdpatro  |
| 10120 | SOFT_MAC   | sdpatro  |
| 19810 | HARD_MOUSE | sdpatro  |
| 19010 | HARD_KB    | sdpatro  |
| 10100 | SOFT_WIND  | johndoe  |
| 10120 | SOFT_MAC   | johndoe  |
| 19810 | HARD_MOUSE | johndoe  |
| 19010 | HARD_KB    | johndoe  |
+-------+------------+----------+
8 rows in set (0.00 sec)
```
Add these rows into the tables the old fashioned way of **INSERT INTO ... VALUES()** in the console.

## Running Our Server
Go to your project directory via terminal and run 
```
$ python MainHandler.py
```
Navigate to **localhost:8888** on the browser, login using **sdpatro** or **johndoe** and we see our landing page. Congrats, we have a simple login app running on a tornado server, all well and good.

If you run into any trouble or having issues with the code, feel free to contact me at **sidharth.patro@outlook.com**.
