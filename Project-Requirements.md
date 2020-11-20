## Got the following requirements by the **client**:

* Being able to use the application in a mobile phone
* Get and save the data in a database for posterior use
* Display that data in a form easy thats easy to understand

Those were the rough requirements added by the **client**, here are a few more that we came up with that might be interesting, have in mind that these are not obligatory and may never be introduced:

* Each data-agregator(an administrator) can be from 1 or more organizations, and an easy to view form to know to what organization he is submitting
* A way for each organization to monitor their own stadistics to help them promote health-programs
* A way to easily add new organizations with recruitment
* A way to export the data easily

Basing ourselves on those requirements, we have decided an usable tech-stack, mainly using Ionic with React and Mongo for the Database.

We want to use Ionic and React as the **client** wants a multiplatform application, this way he can deploy it anywhere he wants without much complication, we also decided on using Mongo as a NoSQL approach to the data might be better as there is a lot of GeoData that will be included in the database