SFAPI uses the Accounts SSO cookie to verify the requesting user is logged in when calling the SFAPI APIs. These are instructions for testing locally for development

**Required items for local testing**

* Local installation of OS Accounts
* Valid Salesforce Contact id from local SFAPI installation

**Steps for testing**

* Create an account in the local OS Accounts installation
* Add the SF Contact id to the User in the Accounts database
  * Log into postgres - `sudo -u postgres psql`
  * Connect to accounts database - `\c ox_accounts_dev`
  * Add the contact id to the user - `update users set salesforce_contact_id = '003U000001i...' where id = 1;`
* Log into local Accounts
* In the SFAPI code, edit the `config/sso.yml` file so development use_sso is set to true. By default, it is set to false for development.
```
development:
  use_sso: true
```
* Start SFAPI server if not started
* Call SFAPI API from browser where user is logged into Accounts - `http://localhost:4004/api/v1/opportunities?os_accounts_id=1`