**The dash.js API offers simple CRUD functionality for our app. It enables you to create datasets, and to add, update and remove entries, remotely, from your application.**

This means that you can create a dashboard, using Dash.js, and then dynamically send data our way.

In order to use the API, you need to create an account in the app, and request an API key from your profile page.

This API uses [JSON Web Token](https://jwt.io/introduction/) in order to let your app communicate directly with our backend.

You need to include your API key with every request. You can include it in the _HTTP header_, as well as inside the _body_ or _query_ parameter of your request. The key should be passed with the property 'token'
> "token": "your token string"

### The API Endpoints:
1. GET: /dash/datasets 
get all datasets by the user
example: https://secret-lowlands-29484.herokuapp.com/dash/datasets?token=yourSecureToken

2. POST: /dash/datasets
create a new dataset
example: 
url: https://secret-lowlands-29484.herokuapp.com/dash/datasets
body: 
{
"token": "yourSecureToken",
"title": "My First Dataset",
"data": [{"id":1, "val":"hello"}, {"id":2, "val":"hi"}],
"shortDescription": "This Dataset contains athlete data from the 2014 summer olympics",
"isPublic": true
}

3. POST: /dash/datasets/:datasetId/entries
update or add entries in an existing dataset
example: 
url: https://secret-lowlands-29484.herokuapp.com/dash/datasets/12345/entries
body: 
{
"token": "yourSecureToken",
"title": "My New Title",
"data": [{"id":1, "val":"hello again"}, {"id":3, "val":"add this entry"}]
}

4. DELETE: /dash/datasets/:datasetId/entries
remove entries in an existing dataset
example: 
url: https://secret-lowlands-29484.herokuapp.com/dash/datasets/12345/entries
body: 
{
"token": "yourSecureToken",
"data": [{"id":1}, {"id":2}, {"_id":1234552847393}]
}

### Parameters: 
token (required, string), title (required, string), data (required, array), shortDescription (optional, string), isPublic (optional, boolean, default: false)

### Additional Notes: 
1. Every entry object in a data array needs to have a unique identifier, which can be named **'id'** or **'_id'**.
2. The data array provided can contain nested objects (objects within objects), but will be flattened before saving to the backend. Hence we recommend you send a flattened array of data. 