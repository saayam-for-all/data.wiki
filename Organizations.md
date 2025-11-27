Saayam For All organization collaborates with all non profit Organizations (NGOs). 

We also collaborate and also compete with for profit organizations. 

When individual volunteers cannot resolve the help requests from the beneficiaries, we fallback on organizations. We play a matchmaking role between the beneficiaries and organizations.

We get organization information into our own database in a few ways. 
- Users first join our app by signing up. They login to our app, go to Profile --> Organization Details page and add their org details in this page. They also categorize their org.
- Our data engineering team scrap the web and collect the information about organizations (both for profit & non profit), dump the data in our AWS S3 data lakes, process this data and keep it ready for our database consumption. Though initially we keep this data files in CSV (Comma Separated Values) format until our database schema is frozen, later on we will move to effective data file formats like Apache Parquet or ORC (Optimized Row Columnar) formats. We also need to support incremental data collection process, maintain the files for this incremental data insertion process into our database.

There is a drawback in storing this organizational data in our own database instance. We have to pay money for its storage (DB storage cost). Also we have the responsibility of maintaining this data ourselves. So, we want to delegate this task to our LLM based Generative AI as much as possible. This process has been described below.

- When our apps need organizational data, they first invoke our Data ML micro service API by passing the unique User ID and the unique Request ID. 
- In turn, Data ML micro service will make a call on our Generative AI micro service by passing the same User ID and Request ID. 
- Generative AI micro service queries our database to get more details from our data for this user and for this request, prepare an appropriate context setting text and fill up an appropriate prompt template with the data it got from our database instance and sends this prompt to a LLM. It also gives an one shot example of the format in which the returned data should be. This data will be converted to a JSON object and returned to the Data ML micro service.
- Data ML micro service augments this data by querying our own database and adds a few more organizations info to the above JSON object and returns the final JSON object to the frontend.
- Frontend shows this data in the UI in a tabular fashion. Here we hyperlink the name of the organization.

The end user can click on the hyperlinked name of any organization that he likes and drill down into another page. At this time, frontend app invokes another API from the Data ML micro service. If this organization exists in our DB, it fetches its data and returns to the frontend. If not, it will make a call on the Generative AI to fetch the required data and returns the data it gets to the frontend.

Finally when we do a match between a beneficiary and an organization, for profit or non profit, if this organization is NOT in our database, we insert ONLY this organization information in our database for future reference purpose. 
