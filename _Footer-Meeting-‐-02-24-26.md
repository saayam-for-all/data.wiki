
## Meeting - 02/24/26
## Time: 1:00 PM PST
## Meeting Leads: Sugandha Agrawal, Prachi Deshpande, Saquib, Sana Desai

## Attendees:
* Ruthwik Dhaipulle
* Ram Kumar Ramasamy
* Syeda Sandbar Asna
* Janhavi Chavan
* Nitesh Adla
* Neharika Rangineni
* Shirsendu Maiti
* Leon Correia
* Anup Balasaheb Pote
* Rohini Patturaja
* Hamsa Ramachandran
* Vignesh Sridhar
* Akanksha Boga
* Anusha Jaganath Poojary

## Topics Discussed
### Database Issues
* Database contains unnecessary and irrelevant columns.
* Government-related information fields are required.
* Organization table needs restructuring.
* Organization details must be verified when entered by users.
* External identity provider ownership is unclear.
* ERD diagram exists but needs revision.
* Need finalized DB schema representation by Thursday.
### LLM Reliability
* LLM responses are not fully trustworthy (hallucination risk).
* Heavy dependency on LLM due to lack of registered organizations.
* App currently showing mock data.
* Saquib implemented a smaller scraping automation directly from an API.
* Three automations scraped so far.
* Scraper pulls fields like organization EID and related columns.
* Discussion on populating database using scraped data instead of relying on LLM.
### App Flow Issues
* Current task flow is not smooth.
* Mock data still active.
* If user requests help, relevant organizations must be shown.
* Introduction of Data Analytics tasks for new volunteers.
4. GitHub Issues
* Issue #91 – Active
* Issue #92 – Closed
* Issue #93 – Closed
* Two new beginner tasks introduced.
## Action Items
* Restructure and clean up database schema.
* Redesign and finalize Organization table structure.
* Finalize DB schema representation by Thursday.
* Update/revise ERD diagram.
* Clarify ownership of external identity provider.
* Integrate Lambda function to replace mock data.
* Lambda to:
* Take user description and subject as input
* Classify into category and subcategory
* Query database and return relevant organizations
* Populate database using scraped API data instead of depending on LLM.
* Reduce LLM dependency for factual organization data.