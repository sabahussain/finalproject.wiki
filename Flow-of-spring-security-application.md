Flow of spring-security application

1.User accesses a URL on a web application
2.The web application refers to web.xml
3.The web.xml matches the URL pattern
4.The control is redirected to DispatcherServlet in Spring framework
5.Spring framework finds that the all URLs are secured and hence displays login page to the user
6.The user enters his login name and password
7.Spring configuration file knows that it has authenticate against the database and hence it accesses the database
8.Spring performs the authentication and authorization against the database and if the credentials are successful then 9.it redirects to the original accessed URL
