# Build test spec

* The application's test spec files are placed in `/test/cypress/integration/app/` .
* Please use Cypress to build the test spec: https://docs.cypress.io/guides/getting-started/writing-your-first-test#Write-your-first-test

* There are other test spec files in `/test/cypress/integration/gadget/` for ensuring the application is worked properly. You don't need to modify them when developing the application.

## Environment variables for testing

You can get configuration and the URL of application and administration page with environment variables in Cypress.

* **Cypress.env('APP_URL')**: The URL to application page.
* **Cypress.env('ADMIN_URL')**: The URL to administration page.
* **Cypress.env('DEV_LOCAL')**: true if you run application in localhost.

* **Cypress.env('values')**: The configuration files will be merged and converted to JSON format.

For example, if you want to use the **auth.username** in `/config/project.yml` in YAML:
````yaml
# /config/project.yml
auth:
  username: user
````

You can use `Cypress.env('values').auth.username` to get the variable:
````js
cy.log(Cypress.env('values').auth.username) 
// user
````