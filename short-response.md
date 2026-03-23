# Short Response Questions

Answer each question below in your own words. Aim for 3–5 sentences per answer. Be specific — use the exact terms and concepts from the lesson.

Your responses will each be evaluated out of 6 points. You can earn 3 points for writing quality and 3 points for the accuracy and precision of the technical content per question.

---

## Question 1: Express vs `node:http`

Express is described as a framework that "wraps" `node:http`. What does that mean? Compare how you would handle a `GET /api/users` request in `node:http` versus in Express. What does Express do for you automatically that you had to write manually with `node:http`?

**Your answer here**:
- *Express* takes `node:http` and simplifies its code, stopping us from repeating code and allowing our code to be a lot more readable.
More specifically it turns boilerplates into a simple and clean middleware machine. Boilerplates consist of if/else statements to match the routes, setting the headers on all responses, calling `res.end()`on all code paths, and parsing query strings.
- In `node:http` I would use the `res.writeHead` which takes the status code and an object containg the content type as the key and its value to handle the `GET /api/users` request and then use `res.end()` to send the stringified data. 
- In express we would use `app.get()` with the url as its parameter along with and a function with the *req and res* as paremeters for the function that handles the request or response.
---

## Question 2: Endpoints, Controllers, and Middleware

What are **controllers** and **middleware** in Express? What are each responsible for and how do they work together to handle incoming requests?

**Your answer here**:

---
- **Controllers** are callbacks that maps the request to a specific endpoint based on the method and url provided in the request, parses the data, and then sends it back to client as a response.
- **Middleware** is a server side action that gives the server an action to complete while in the process of completing the request sent from the client. It's like checkpoints that the request goes through before being sent to the client.
- The client sends the an http request, the request passes through the middleware functions, the middleware functions handle the task that apply to different routes like parsing, checking if a user is authenticated, logging by recording the time or details of the request, and passing control where we use `next()` to pass it through the next function(checkpoint) in the chain, if we fail to use `next()` the request will hang.
- The Controller which is the last stop for the request before being sent back to the server, then handles the logic based on its endpoint, which often insist of fetching data, processing an order and ending the cycle by using `res.json()` or `res.send()` which terminates the request.

## Question 3: Query Strings and Route Parameters

How are **query strings** and **route parameters** similar? How are they different? In your answer, provide an example of when you would use each.

**Your answer here**:

---
- **Route Parameters** and **Query Strings** are tools used to pass information from the client to the server through the url.
- **Route parameters** are placeholders in the express route path, without a provided value for that segment in the url, the route will not be matched. They are defined with a colon Ex: `(:id)`
- **Query Strings** are optional key value pairs that are added to the end of a URL after a **'?'**
- Query Strings are used when we want to change how a list of things are displayed. EX: **GET /products
URL: **/products?category=electronics&sort=price_low**

- Route parameters are used when we are looking for a specific thing in the database. EX: **GET /products/:productId**
URL: **/products/5501**

## Question 4: Same-Origin Requests

For API fetch calls from a client-side application, explain the difference between fetching from endpoints with relative paths like `/api/quotes` and fetching from endpoints with a full URL like `https://dog.ceo/api/breeds/image/random`. Why do we not send a fetch using a url like `http://localhost:8080/api/quotes`?

**Your answer here**:
- When using **relative paths**, the browser automatically attaches the origin of the site  currently in the address bar. It works in every enviroment without changing a single line of code.
- We only use a **full url** when the data lives on a different server that we do not control. Since the origin is different the external server must support **CORS** to allow our site to access the data.
- We avoid send fetches using urls like `http://localhost:8080/api/quotes` for multiple reason:
    - To avoid deployment failure, pushing code containing localhost to a real server will cause the users browser to find the API on their own computer, not the server. 
    - Relative paths ignore the port entirely while hardcoded urls break
    - localhost is usually http while production sites are https. Browsers avoid loading insecure http data on a secure https site.
