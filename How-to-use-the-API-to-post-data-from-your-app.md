**Our API enables you to create datasets, and to add, update and remove entries remotely, from your application.**

In order to use the API, you need to create an account in the app, and request an API key from the profile page.

This API uses [JSON Web Token](https://jwt.io/introduction/) in order to let your app communicate directly with our backend.

You need to include your API key with every request. You can include it in the _HTTP header_, as well as inside the _body_ or _query_ parameter of your request. **"token": "your token string"**

