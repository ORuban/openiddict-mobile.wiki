# Heroku PostgreSQL

## Steps
1. Install Heroku Postgre app

   Go to https://elements.heroku.com/addons/heroku-postgresql


2. Prepare the Connection String

   > General connection string template could be found on [connectionstrings.com](https://www.connectionstrings.com/postgresql/)


    Minimum version of Connection string should be the following:

    ```
    User ID=<User>;Password=<Password>;Host=<Host>;Port=<Port>;Database=<Database>;Pooling=true;Use SSL Stream=True;SSL Mode=Require;TrustServerCertificate=True;"
    ```

    > Heroku requires the SSL to be enabled.

    To find parameter's values:
    - go to [data.heroku](https://data.heroku.com)
    - select your Postgre app in the list
    - go to 'Settings' tab 
    - click 'View credentials' button against 'Database Credentials'  

---


### Related links:

1. Heroku Postgres overview [home page](https://www.heroku.com/postgres).
2. Heroku PostgreSQL [documentation](https://devcenter.heroku.com/articles/heroku-postgresql) 
3. [Connecting to Heroku Postgres Databases from Outside of Heroku](https://devcenter.heroku.com/articles/connecting-to-heroku-postgres-databases-from-outside-of-heroku) documentation article