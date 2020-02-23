# 1. Get Data
Get data from your newsroom's CMS.

We got our data as a ZIP file exported from [NAME OF SOFTWARE]

# 2. Unpack Data
Extract the zip and organize data into Articles

We used a Python script, [unpack-articles.py](https://github.com/kmcurry/story-where/blob/master/unpack-articles.py) to create a directory of XML Article files
> If filename ends in .xml and has classifier tag with value attribute set to article, move file to ~/articles/../filename.xml"

# 3. Load Data
Load organized Articles XML files into a database.

We used a Python script, [articles-to-db.py](https://github.com/kmcurry/story-where/blob/master/articles-to-db.py), and loaded into PostgreSQL

# 4. Transform and Load Google NLP
Process the Article XML files with Google NLP and load the results into the database.

We used a Python script, [nlp-run.py](https://github.com/kmcurry/story-where/blob/master/nlp-run.py), to transform with Google NLP. We used another Python script, [nlp-to-db.py](https://github.com/kmcurry/story-where/blob/master/nlp-run.py), to load the result into the database.

_Note: [6 Article XML files](https://github.com/kmcurry/story-where/blob/master/nlp-run.py#L17) that were too long to process. This is a TODO, aka, Tech Debt._

# 5. Transform and Load Geocoding
Process the Entities in the databse with Google Maps API and load the results into the database.

We used a Python script,[nlp-run.py](https://github.com/kmcurry/story-where/blob/master/geocode-run.py), to download Entities from the database and transform them with Google Maps API. We use another Python script, [geocode-to-db.py](https://github.com/kmcurry/story-where/blob/master/geocode-run.py), to load the results into the database.