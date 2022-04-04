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
    PASSWORDEXCHANGE_ENCRYPTIONSERVICE: name of the grpc host/service for encryption (see app/encryption__
    PASSWORDEXCHANGE_DATABASESERVICE: name of the grpc host/service for database (see app/database)
    PASSWORDEXCHANGE_HCAPTCHA_SECRET: Hcaptcha_secret (Currently mandatory)
    PASSWORDEXCHANGE_HCAPTCHA_SITEKEY: HCAPTCHA Secret (Currently Mandatory)

    #SLACKBOT Configuration
    OAUTHDB_PASSWORD: DB password for oauth setup
    OAUTHDB_USER: OAUTH USERNAME For oauth setup
    OAUTHDB_NAME: DB NAME for oauth setup

    #The below can be found in slack's developer/bot site. Under basic information
    SLACK_SIGNING_SECRET: Signing_secret
    SLACK_BOT_TOKEN: bot_token (this may not be necessary)
    SLACK_CLIENT_ID: Client_id
    SLACK_CLIENT_SECRET: client_secret

    #DELETE MESSAGES  Cron user
    DELETEMESSAGES_PASS: password for delete messages cron
    DELETEMESSAGES_USER: username for delete messages cron 
 
    #Gin-gonic variables for the webserver
    PORT: The port the webserver operates on, Default is 8080
    GIN_MODE: release #Since we use gin-gonic web router, we can set this to determine logging. (default is debug
</pre>
