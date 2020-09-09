Using a .env file with Salesforce credentials allows developers to test using data from the Salesforce sandbox. This should not be used for Travis and the .env file should not be committed to Github. There is a [.env-sample](https://github.com/openstax/openstax-salesforce-api/blob/master/.env-sample) file to get you started.

The steps are
 - Create a .env file at the root of your openstax-salesforce-api checkout and copy the Salesforce fields in .env-sample to your .env file
 - Fill in the needed credentials for the Salesforce sandbox.
 - The .env file is already blocked in .gitignore. Make sure this does not change. **DO NOT COMMIT YOUR .env FILE.**
 - Code needing to connect via the openstax_salesforce gem should now have access to the Salesforce Sandbox.
 - Any specs should use mocked data or cassettes, not the .env file 
 