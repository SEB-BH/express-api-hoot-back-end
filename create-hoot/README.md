<h1>
  <span class="headline">Hoot Back-End</span>
  <span class="subhead">Create Hoot</span>
</h1>

**Learning objective:** By the end of this lesson, students will be able to implement and test a POST route, allowing them to securely add new blog posts to the database and return the created posts as JSON responses.

## Overview

In this section, we will make a route to create a new hoot. This route will be a `POST` request to `/hoots`, and will return a JSON response with the new hoot document. The purpose of this route is to handle data that is sent along with a **form submission**.

We will be following these specs when building the route:

- CRUD Action: CREATE
- Method: `POST`
- Path: `/hoots`
- Response: JSON
- Success Status Code: `201` Created
- Success Response Body: A new hoot object
- Error Status Code: `500` Internal Server Error
- Error Response Body: A JSON object with an error key and a message describing the error

## Create a `hootsRouter`

Before we can start writing the route and controller function, we'll need to create a `hootsRouter` and mount it to `server.js`.

Run the following commands in your terminal:

```bash
touch controllers/hoots.js
```

Add the following boilerplate to `controllers/hoots.js`.

```js
// controllers/hoots.js

const express = require("express")
const Hoot = require("../models/hoot.js")


// add functions here

module.exports = {}
```

In `server.js`, let's import the `hootsRouter` and add it to our `'/hoots'` route.

Add the following to `server.js`:

```jsx
// server.js

const hootCtrl = require('./controllers/hoots')
```

## Code the Controller Function

Let’s break down what we’ll do inside the controller function step by step:

1. **Add the logged-in user as the author**  
   Before creating a new `hoot`, we’ll add the logged-in user’s ID (`req.user._id`) to the `req.body.author`. This ensures that the logged-in user is recorded as the author of the `hoot`.

2. **Create the hoot**  
   We’ll use the `create()` method from the `Hoot` model, passing in `req.body`. This method will create a new `hoot` document.

   - At first, the `author` property in this document will only have the user’s ID (an ObjectId).
   - To include the full user information, we’ll add the complete `user` object (already available in `req`) to the new `hoot`.

   > 💡 This step is important so that the new `hoot` can immediately display the author’s details on the client side.

3. **Send the response**  
   After creating the new `hoot`, we’ll send it back as a JSON response. This way, the client can immediately show the new hoot with all its information.

Add the following to `controllers/hoots.js`:

```jsx
// controllers/hoots.js

const create = async (req, res) => {
  try {
    req.body.author = req.user._id
    const hoot = await Hoot.create(req.body)
    hoot._doc.author = req.user
    res.status(201).json(hoot)
  } catch (err) {
    res.status(500).json({ err: err.message })
  }
}

module.exports = {
    create,
}
```

> 💡 When we use Mongoose's `create()` method, the new `hoot` is not just a regular JavaScript object—it’s a **Mongoose document**. This document includes an extra `_doc` property, which holds the actual data retrieved from MongoDB. Normally, we don’t need to worry about this, but since we’re updating the `author` property before sending the response, we’ll need to access the `hoot._doc` property to work with the actual data.
>

## Define the route

Next we'll define a route that listens for `POST` requests on `'/hoots'` inside `server.js`:

```js
// server.js

// Hoot Routes
app.post('/hoots', verifyToken, hootCtrl.create)
```

> 🏆 Adding `verifyToken` directly to this route guarantees its protection, independent of the order in which middleware is applied elsewhere in the application. This approach is the recommended method for handling authentication when securing routes individually.

## Test the route in Postman

Now that we have finished the route let's test it with Postman. We'll do this by sending a `POST` request to

```sh
http://localhost:3000/hoots
```

Recall that our `hootSchema` has the following data fields:

```js
// models/hoot.js

const hootSchema = new mongoose.Schema({
    title: {
        type: String,
        required: true,
    },
    text: {
        type: String,
        required: true,
    },
    category: {
        type: String,
        enum: ['News', 'Games', 'Music', 'Movies', 'Sports', 'Other'],
        default: 'Other',
    },
    author: {
        type: mongoose.Schema.Types.ObjectId,
        ref: 'User'
    },
    comments: [commentSchema],
}, {timestamps: true})
```

In **Postman**, make a new `POST` request called **Create**.

![Add request](./assets/add-request.png)

> ❗ Be sure to add this request to your **Hoot** collection.

Add the following URL:

```sh
http://localhost:3000/hoots
```

Since this request requires authentication, we'll need to give **Postman** access to our token from the previous step.

Select the **Authorization** tab, and make sure the **Type** is set to **Inherit auth from parent**.

![Auth](./assets/auth.png)

Within the **Body** tab, select **raw**, and change the **Text** dropdown to **JSON**. Next, add the following test data to the body:

```json
{
  "title": "Big News",
  "category": "News",
  "text": "hoot Text"
}
```

Your request in **Postman** should look something like this. Note the changed values highlighted below, and don’t forget to save:

![Request](./assets/request.png)

If your request was successful, you should see something like the response below:

![Response](./assets/response.png)
