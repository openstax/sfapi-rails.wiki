### Access using SSO Cookie

Openstax Salesforce API (SFAPI) has APIs for individual Salesforce Objects. All can be queried by a Salesforce object id or by other parameters as detailed below. The API looks for an SSO cookie to verify the user is logged in. This API should be used by a web UI.

## Books

| API | Parameter | URL |
| :-------------: | :----------: | :----------: |
| All books 20 to a page|  None | /api/v1/books |
| All books - next page   | page=[number] | /api/v1/books?page=2 |
| Book by name | ?name=[book name] | /api/v1/books/search?name=Chemistry |
| Book by Salesforce id | None | /api/v1/books/[salesforce id] |

## Campaign Members

| API | Parameter | URL |
| :-------------: | :----------: | :----------: |
| All campaign members 20 to a page|  None | /api/v1/campaign_members |
| All campaign members - next page   | page=[number] | /api/v1/campaign_members?page=2 |
| Campaign Member by Salesforce id | None | /api/v1/campaign_members/[salesforce id] |

## Campaigns

| API | Parameter | URL |
| :-------------: | :----------: | :----------: |
| All campaigns 20 to a page|  None | /api/v1/campaigns |
| All campaigns - next page   | page=[number] | /api/v1/campaigns?page=2 |
| Campaign by Salesforce id | None | /api/v1/campaigns/[salesforce id] |

## Contacts

| API | Parameter | URL |
| :-------------: | :----------: | :----------: |
| All contacts 20 to a page|  None | /api/v1/contacts |
| All contacts - next page   | page=[number] | /api/v1/contacts?page=2 |
| Contact by email | ?email=[email address] | /api/v1/contacts/search?email=bob@example.com |
| Contact by Salesforce id | None | /api/v1/contacts/[salesforce id] |

## Leads

| API | Parameter | URL |
| :-------------: | :----------: | :----------: |
| All leads 20 to a page|  None | /api/vi/leads |
| All leads - next page   | page=[number] | /api/v1/leads?page=2 |
| Lead by os_accounts_id | ?os_accounts_id=[OS Account id] | /api/v1/leads/search?os_accounts_id=123456 |
| Lead by Salesforce id | None | /api/v1/leads/[salesforce id] |

## Lists

| API | Parameter | URL |
| :-------------: | :----------: | :----------: |
| All public Pardot lists|  None | /api/vi/lists |
| Subscribe to a list | None | /api/v1/lists//[list id]/subscribe |
| Unsubscribe to a list | None | /api/v1/lists//[list id]/unsubscribe |

## Opportunities

| API | Parameter | URL |
| :-------------: | :----------: | :----------: |
| All opportunities 20 to a page|  None | /api/v1/opportunities |
| All opportunities - next page   | page=[number] | /api/v1/opportunities?page=2 |
| Opportunity by os_accounts_id | ?os_accounts_id=[OS Account id] | /api/v1/opportunities/search?os_accounts_id=123456 |
| Opportunity by Salesforce id | None | /api/v1/opportunities/[salesforce id] |
| Create Opportunity | json with Opportunity data | Post /api/v1/opportunities/ |
| Update Opportunity | json with Opportunity data | Put/Patch /api/v1/opportunities/ |

Sample Opportunity json
```
opportunity_data = { opportunity: {
      'salesforce_id': '',
      'term_year':'2019 - 20 Spring',
      'book_name':'Behavior',
      'contact_id':'0037X00000cVyfIQAS',
      'new':true,
      'close_date':'2020-09-02',
      'number_of_students': 123,
      'class_start_date':'2020-09-02',
      'school_id':'001U0000007gj6EIAQ',
      'book_id':'zA9gH44q',
      'name': 'OS Salesforce API',
      'stage_name': 'Confirm Adoption Won'
      }
    }
```

## Schools

| API | Parameter | URL |
| :-------------: | :----------: | :----------: |
| All schools 20 to a page|  None | /api/v1/schools |
| All schools - next page   | page=[number] | /api/v1/schools?page=2 |
| School by name | ?name=[school name] | /api/v1/books/search?name=Rice University |
| School by Salesforce id | None | /api/v1/schools/[salesforce id] |


## Mailing Lists

| API | Parameter | URL |
| :-------------: | :----------: | :----------: |
| All public mailing lists, available for subscription | None | /api/v1/lists |
| All lists currently subscribed to by the user (this might move to /users) | None | /api/v1/lists/[user salesforce id] |
| Subscribe to a mailing list | None | /api/v1/lists/subscribe/[list id]/[user salesforce id] |
| Unsubscribe from a mailing list | None | /api/v1/lists/unsubscribe/[list id]/[salesforce id] |


## Users

| API | Parameter | URL |
| :-------------: | :----------: | :----------: |
| Opportunity, Contact and Lead for user in SSO cookie | none | /api/v1/users |

Sample Return Json
```
{
    "opportunity": [
        {
        "id": 26,
        "salesforce_id": "006U000000ZH4uAIAT",
        "term_year": "2015 - 16 Spring",
        "book_name": "Biology",
        "contact_id": "003U000001hcCzuIAE",
        "new": true,
        "created_at": "2020-08-03T18:54:06.581Z",
        "updated_at": "2020-09-08T14:00:39.431Z",
        "close_date": "2016-01-05T00:00:00.000Z",
        "stage_name": "Confirmed Adoption Won",
        "update_type": "New Business",
        "number_of_students": null,
        "student_number_status": "Annualized",
        "time_period": "Semester",
        "class_start_date": "2016-01-05T00:00:00.000Z",
        "school_id": "001U0000007gjDyIAI",
        "book_id": "a0ZU0000008pytKMAQ",
        "lead_source": null,
        "salesforce_updated": true,
        "os_accounts_id": null,
        "name": "Biology - 2015 - 16 - Jennifer Example"
        }
    ],
    "contact": [
        {
        "id": 11634,
        "salesforce_id": "003U000001i3mWpIAI",
        "name": "Bonnie Example",
        "first_name": "Bonnie",
        "last_name": "Example",
        "email": "bexample@example.edu",
        "email_alt": null,
        "faculty_confirmed_date": null,
        "faculty_verified": null,
        "last_modified_at": "2020-02-05T03:04:36.000Z",
        "school_id": "001U0000007gjOKIAY",
        "school_type": "Technical/Community College (2)",
        "send_faculty_verification_to": null,
        "all_emails": "bexample@example.edu",
        "confirmed_emails": null,
        "adoption_status": "Not Adopter",
        "created_at": "2020-09-15T21:09:39.997Z",
        "updated_at": "2020-09-15T21:09:39.997Z",
        "grant_tutor_access": false
        }
    ],
    "lead": [
        {
        "id": 21255,
        "first_name": "Bob",
        "last_name": "Example",
        "salutation": null,
        "subject": "Biology;Macro Econ",
        "school": "Rice University",
        "phone": "555-5555",
        "website": "http://www.ece.example.edu/boba",
        "status": "Converted",
        "email": "bob@example.edu",
        "source": "OSC Faculty",
        "newsletter": "true",
        "newsletter_opt_in": "true",
        "adoption_status": "Confirmed Adoption Won",
        "num_students": 30,
        "os_accounts_id": "1",
        "accounts_uuid": null,
        "application_source": "Accounts",
        "role": "Faculty",
        "who_chooses_books": null,
        "verification_status": null,
        "finalize_educator_signup": false,
        "created_at": "2020-07-17T15:07:19.947Z",
        "updated_at": "2020-07-17T15:07:19.947Z",
        "salesforce_id": "00QR000000Gov6dMAB",
        "name": null
        }
    ]
}
```

### Accessing using a Token

Backend applications can access the above APIs by requesting a token and sending the token as an authentication header with the API request.

**Using A Token**

* An application must be setup as an OAuth application. Any OS Accounts admin can login at ```[SFAPI domain]/login``` and add their application.
* Once the application is setup for Oauth, the client id and client secret is used to get a token. Example using curl:
```
curl -X POST [SFAPI domain]/oauth/token \
    -F grant_type=client_credentials \
    -F client_id=client-id-goes-here \
    -F client_secret=client-secret-goes-here
```
* The return should look like this:
``` {"access_token":"token-is-here","token_type":"Bearer","expires_in":7200,"created_at":1611930060} ```
* Any of the above APIs can then be called using the token. An example curl command:
'''
curl -H 'Authorization: Bearer token-goes-here' \
    [SFAPI domain]/api/v1/books
```
* The return should be the json data requested