Obviously, this is NOT a replacement for complex SQL queries OR reports. 

But an application is much more than a collection of complex SQL queries — although that is the unfortunate reality for most applications today, especially those used within companies.

This is why we spent many years building enterprise applications to ensure that everything we mention here is actually possible to do successfully.

The most important part of an application is the scaffolding - the login page, home page, menu items, etc. — everything that takes the user to where she wants to go. Rendering this can get painfully slow because it has devolved into a complex SQL query behind the scenes, which evaluates what areas the user can access.

No matter how complex your security logic is, it is very easy to evaluate it when everything you need is stored in the cache. The performance and scalability benefits of using the cache instead of the database cannot be understated. 

This is why we cache that data and evaluate all of that using Redis for our management portal: [https://transparent.azurewebsites.net](https://transparent.azurewebsites.net)