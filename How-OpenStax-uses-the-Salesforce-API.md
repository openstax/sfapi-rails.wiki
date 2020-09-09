**NOTE: This documentation is focused on Rails app usage, but the use by Django is similar with the exception of how the app connects to the API.**

### Salesforce Environments

There are 2 sandboxes (test instances of our Salesforce data) and production.

 * tutorqa Sandbox
   * used for dev and qa environments
 * staging Sandbox
   * used for staging environments
 * Production
   * the production instance of Salesforce 

### Credentials for the API

 * All applications use the same Salesforce user to access the API in all environments. 
 * The user's credentials are set in production and copied down to the sandboxes
 * **It is very important that the user's credentials are not checked into Github.** 
 * If that happens, it will cause a reset of the credentials and all Rails applications will need to be redeployed. It is not the end of the world, but can be time consuming.

### Accessing the API

 * The Salesforce API is accessed using the [openstax_salesforce](https://github.com/openstax/openstax_salesforce) gem
 * The openstax_salesforce gem is a wrapper around the API and provides access to Salesforce objects
 * The openstax_salesforce gem uses the [active_force](https://github.com/openstax/active_force) gem which was also developed by OpenStax