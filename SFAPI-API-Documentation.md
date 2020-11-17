Openstax Salesforce API (SFAPI) has APIs for individual Salesforce Objects. All can be queried by a Salesforce object id or by other parameters as detailed below.

**Books**

| API | Parameter | URL |
| :-------------: | :----------: | :----------: |
| All books 20 to a page|  None | /api/vi/books |
| All books - next page   | page=[number] | /api/vi/books?page=2 |
| Book by name | ?name=[book name] | /api/vi/books?name=Chemistry |
| Book by Salesforce id | None | /api/vi/books/[salesforce id] |

**Campaign Members**

| API | Parameter | URL |
| :-------------: | :----------: | :----------: |
| All campaign members 20 to a page|  None | /api/vi/campaign_members |
| All campaign members - next page   | page=[number] | /api/vi/campaign_members?page=2 |
| Campaign Member by Salesforce id | None | /api/vi/campaign_members/[salesforce id] |

**Campaigns**

| API | Parameter | URL |
| :-------------: | :----------: | :----------: |
| All campaigns 20 to a page|  None | /api/vi/campaigns |
| All campaigns - next page   | page=[number] | /api/vi/campaigns?page=2 |
| Campaign by Salesforce id | None | /api/vi/campaigns/[salesforce id] |

**Contacts**

| API | Parameter | URL |
| :-------------: | :----------: | :----------: |
| All contacts 20 to a page|  None | /api/vi/contacts |
| All contacts - next page   | page=[number] | /api/vi/contacts?page=2 |
| Contact by email | ?email=[email address] | /api/vi/contacts?email=bob@example.com |
| Contact by Salesforce id | None | /api/vi/contacts/[salesforce id] |

**Leads**

| API | Parameter | URL |
| :-------------: | :----------: | :----------: |
| All leads 20 to a page|  None | /api/vi/leads |
| All leads - next page   | page=[number] | /api/vi/leads?page=2 |
| Lead by os_accounts_id | ?os_accounts_id=[OS Account id] | /api/vi/leads?os_accounts_id=123456 |
| Lead by Salesforce id | None | /api/vi/leads/[salesforce id] |

**Opportunities**

| API | Parameter | URL |
| :-------------: | :----------: | :----------: |
| All opportunities 20 to a page|  None | /api/vi/opportunities |
| All opportunities - next page   | page=[number] | /api/vi/opportunities?page=2 |
| Opportunity by os_accounts_id | ?os_accounts_id=[OS Account id] | /api/vi/opportunities?os_accounts_id=123456 |
| Opportunity by Salesforce id | None | /api/vi/opportunities/[salesforce id] |
| Create Opportunity | json with Opportunity data | Post /api/vi/opportunities/ |
| Update Opportunity | json with Opportunity data | Put/Patch /api/vi/opportunities/ |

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

**Schools**

| API | Parameter | URL |
| :-------------: | :----------: | :----------: |
| All schools 20 to a page|  None | /api/vi/schools |
| All schools - next page   | page=[number] | /api/vi/schools?page=2 |
| School by name | ?name=[school name] | /api/vi/books?name=Rice University |
| School by Salesforce id | None | /api/vi/schools/[salesforce id] |