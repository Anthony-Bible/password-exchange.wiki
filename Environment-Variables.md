Below are the environment variables:

<pre>  
    PASSWORDEXCHANGE_EMAILUSER: The user to connect to the smtp server with
    PASSWORDEXCHANGE_EMAILPASS: The password to connect to the smtp user with
    PASSWORDEXCHANGE_EMAILHOST: The SMTP Server (E.G. email-smtp.us-west-2.amazonaws.com)
    PASSWORDEXCHANGE_EMAILPORT: SMTP PORT
    PASSWORDEXCHANGE_HOST: Base URL for the server, this is used for linking in emails and the confirmation page
    PASSWORDEXCHANGE_DBNAME: Database Name
    PASSWORDEXCHANGE_DBHOST: Database host
    PASSWORDEXCHANGE_DBPASS: Dataabase Password
    PASSWORDEXCHANGE_DBUSER: Database User
    PASSWORDEXCHANGE_DBPORT: Database Port (3306)
    PORT: The port the webserver operates on, Default is 8080
    GIN_MODE: release #Since we use gin-gonic web router, we can set this to determine logging. (default is debug)
</pre>
