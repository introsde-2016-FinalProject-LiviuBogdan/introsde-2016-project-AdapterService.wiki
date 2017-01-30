#Welcome to the introsde-2016-project-AdapterService wiki!

## Heroku Link: https://virtual-lifecoach-external.herokuapp.com/adapter

### External API Pixabay Service
Interacts via REST to the Pixabay api.
Answers requests from Storage Service also via REST

### REST request

**GET /pixabay/{topic} :** _returns a String with random url based on given topic (eg. cats). _
it makes a REST request to the Pixabay API.

For information regarding Pixabay see: https://pixabay.com/api/docs/