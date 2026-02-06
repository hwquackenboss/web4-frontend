## Deploying the Web 4 Frontend
- If using with the API running locally, it should be ready to go
- **Students will have to update the .env.production to point their live api url**
- The .env.production file is used when you build the app with **npm run build**
- We need to go live with this app so that we can be working with the production API
  - TODO: show students how to set up a subdomain in cpanel for this app (call it **apiadmin**)
  - To compile the project: **npm run build**
  - Copy the contents of the dist folder to the folder that was created for the subdomain
  - Try it out in the browser (it won't work, but note the following 2 items)
    - The API calls won't work - (cPanel sets the CSP header that block it - we'll fix this)
    - The routing doesn't completel work (ex: try to manually navigate to the login page)

### To Fix the Routing (and to fix part of the CSP problem)
Add an **.htaccess** file (this should go into the same folder that you put your react app code into on cPanel)

Here's the htaccess file **replace the api url (this assumes that your subdomain is 'api' - change that if needed)**:
```md
RewriteEngine on
#If the file being requested exists, then do not redirect:
RewriteCond %{REQUEST_FILENAME} !-f
#If the directory being requested exists, then do not redirect:
RewriteCond %{REQUEST_FILENAME} !-d
#Redirect all requests for this folder (and children) to index.html 
RewriteRule ^.*$ index.html [L,QSA]

Header always set Content-Security-Policy "default-src 'self'; connect-src 'self' https://api.YOURDOMAIN.COM; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; font-src 'self' data:;"
```
To fix the CSP problem in your API project, update your helmet code in **app.js**
(we may have to move this code up before any other code (after express is initialized) but i dont' think so):
```js
const helmet = require("helmet");
// this uses the default settings for helmet, which includes CSP headers that can complicate things for us:
//app.use(helmet()); 

// Since this is a JSON API, we can disable the CSP (Content Security Policy) middleware
// Note that this is safe to do because we are not serving any HTML pages (only JSON responses)
app.use(
  helmet({
    contentSecurityPolicy: false, // Disable CSP for JSON API
    crossOriginEmbedderPolicy: false, // Sometimes needed if serving images/files
  })
);
```
[For more info on the Content-Security-Policy header](https://webcoder.club/http/content-security-policy-header.html)

**NOTE THAT WE SHOULD NOT HAVE TO WORRY ABOUT THIS WITH OUR REACT NATIVE APP BECAUSE THERE IS NO BROWSER
INVOLVED (browsers enforce content-security-policies)**

# The Frontend Code
The students should have a pretty good understanding of all the code:
- The navigation (routes) in App.jsx
- UsersPage.jsx
  - the routes
  - this file gets all the users and passes them as a prop into the UserList
- UserContext.jsx
  - I imagine this may take some time to understand, but it's crucial
- Review the axios-config.js
  - It intercepts requests and adds the token to the Authorization header
- UserForm.jsx
  - May or may not receive a userId param via the router
  - If there is a userId param, then we are editing an existing user
  - If there is no userId param, then we are creating a new user
 
Regarding the password (in the UserForm component)
- When creating a new user, the password is required, and it must match the confirmPassword
- When editing an existing user, the password is optional
  - If it is empty, then it indicates that although the user was edited, their password did not change
  - If it is NOT empty, then it indicates that their password has been changed (and therefore must be updated by the API )