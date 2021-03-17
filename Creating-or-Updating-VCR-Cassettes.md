## General Info

* VCR Cassettes are used to mock transactions for updating Salesforce, Accounts or any outside application.
* If you have a .env file setup for connecting to Salesforce, it will be used by VCR. Nothing extra is needed.

## Creating or Updating a cassette

* If you are updating a cassette, delete the existing cassette from `spec/cassettes`
* Run the spec file of the test that is being updated as you normally would, but prefix the run command with `VCR_OPTS_RECORD=new_episodes`
  * Example: `VCR_OPTS_RECORD=new_episodes bundle exec rspec spec/lib/push_opportunity_to_salesforce_spec.rb`
* Verify the cassette by running the same test without the prefix
  * Example: `bundle exec rspec spec/lib/push_opportunity_to_salesforce_spec.rb`
* **Be sure to check that the sf_setup.yml file does not contain your Salesforce Credentials before uploading to Github**
* When updating the cassettes, it might be necessary to modify the Salesforce Ids used in the mock data. The error "INSUFFICIENT_ACCESS_ON_CROSS_REFERENCE_ENTITY" most likely means the Ids are no longer in the Sandbox.
  * Using psql delete the data in the tables with the ids, ```delete from [tablename];```
  * Reload the table using the rake tasks [listed on the wiki](https://github.com/openstax/openstax-salesforce-api/wiki/Pull-Salesforce-data-using-Rake-task)
  * Select new ids from the updated tables