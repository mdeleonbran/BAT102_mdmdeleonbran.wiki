## Research Aim : 
Leverage key words associated to each database publication to understand the trends in databases contents and topic over time.

## Research questions: 

1. What are the 5 most common key-words associated to old databases (published more than 20 years ago), databases published 20 to 10 years ago, and recent databases (published in the last 10 years)?

**Hypothesis** : Common associations with words create an overall connotation to databases over time

**Methods** : I used excel functions to create common words in data bases and when they were used

**Potential visualizations**: None 

2. When are the first databases using "DNA", "COVID" and "Protein" published and what is the evolution over time of this key word?

**Hypothesis** : DNA was most commonly used before and Covid became more prominent when it was prominent

**Methods** : Use countifs function in excel

**Potential visualizations**: Table 

3. What is the proportion available vs unavailable databases using "Human", "Mice" and "Bacteria" as key-word?

**Hypothesis** : Human is most commonly available compared to Mice and Bacteria

**Methods** : Use excel functions to compare

**Potential visualizations**: Table Data
## Dataset description:

111989 entries (1 entry per database and keywords), each database can have several entries according to the number of keywords associated with that database. Additionally, in tab 2, the complete list of keywords included is available. Excluded the Databases never online.


## Variables included:
- db_id : Unique identifier for the database in JL_DB dataset
- first_publication : Date of the first article publication of the database
- available : TRUE if the database is available online in 2024, FALSE if not
- Keywords : Keyword associated to the database


