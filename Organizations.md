Saayam For All organization collaborates with all non profit Organizations (NGOs). 

We also collaborate and compete with for profit organizations. 

When individual volunteers cannot resolve the help requests from the beneficiaries, we fallback on organizations. We play a matchmaking role between the beneficiaries and organizations.

We get organization information into our own database in a few ways. 
- Users first join our app by signing up. They login to our app, go to Profile --> Organization Details page and add their org details in this page. They also categorize their org.
- Our data engineering team scrap the web and collect the information about organizations (both for profit & non profit), dump the data in our AWS S3 data lakes, process this data and keep it ready for our database consumption. Though initially we keep this data files in CSV (Comma Separated Values) format until our database schema is frozen, later on we will move to effective data file formats like Apache Parquet or ORC (Optimized Row Columnar) formats. We also need to support incremental data collection process, maintain the files for this incremental data insertion process into our database.