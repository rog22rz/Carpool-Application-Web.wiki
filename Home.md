Welcome to the t05-web wiki!

# SPRINT 3
This web page lets our CarpoolApp admins have a fleet overview status and rank routes, passengers and drivers according to varying criteria.

**General Features**

In this sprint, we were asked to implement a Vue.js web application do to support system admins of our CarpoolApp. Our web app is separated into tabs which include three categories: drivers, passengers and routes.

**Web App View 1: Fleet Status Overview**

* This view provides separate listings of all active drivers, passengers and routes. All of these listings can be sorted according to the object's features (i.e. routes can be sorted by driver name, starting point, destination and ID number). Our .js methods implemented in the code allow the sorting of all the elements in the array according to the feature selected. 
* The system allows for checking the status of all active drivers and passengers currently in the network.
* User can filter any one of the categories by typing into a search bar implemented at the top of the page. This search bar supports partial matching.

**Web App View 2: Rankings**

* Allows to sort top performing drivers and passengers by either distance covered or price.
* Allows to sort routes.
* Allows admins to filter each category by selecting a time frame with a start and end date. 
* All sorting is done by clicking on the table header of the column to be sorted.

**Bugs**

![](https://scontent.fyhu1-1.fna.fbcdn.net/v/t1.15752-9/46712083_503709620124519_3789387106242002944_n.png?_nc_cat=105&_nc_ht=scontent.fyhu1-1.fna&oh=e1b0e1d0d664615b0699a5e243dba199&oe=5C800B10)

We first encountered a major bug when trying to connect the backend to our web application. When asking the TA, it was first thought that the changes to be made to the backend had not correctly been done. However, we do not believe this is the case. We then tried running our website on a different browser, to no avail. Furthermore, we attempted more corrections by following TA recommendations without success.

For this reason, all of the data currently viewable by the admin website is simulated. All elements were created in the code itself. 

Furthermore, we were unable to deploy the application to Heroku. The link to the web page is the following, but as you can see it shows an application error which we were unable to resolve.
* `https://carpoolapp-web.herokuapp.com/`

To run the Web front end, please use the `npm run dev` command. 

**Technical Work**

Our system is based on Model-View-Controller (MVC). The model is implemented using UMPLE. The view is implemented using Android Studio from last sprint (sprint 2). The controller is implemented using the controller methods written in Java and hosted on Heroku. Finally, our web front end is implemented using Vue.js.

**Knowledge Acquisition**

In this sprint, our team was introduced to Vue.js and to coding in HTML and JavaScript. We found that we had to do quite a bit of research in order to become sufficiently familiar with these languages in order to code our website. However, we quickly became proficient with these languages and tools and now find that they are quite useful and pleasant to work with. 
