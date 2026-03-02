# Proposed System Design
## System Architecture
The Paw Match system will be structured as a 3-tier architecture, alongside a handful of separate service modules, to properly separate concerns, maximize maintainability, and support the potential for future scalability. The 3 tiers are as follows: client/front-end layer, business/application layer, data layer. This general architecture will be combined with service modules that support email notifications and recommendations. 

Tier 1: The client layer consists of a user-facing interface built with React.js that will be accessible on the internet. It will handle all user interactions and provide functionality for a variety of crucial user stories, including authentication, browse/search and discovery, administration, saving, and notifications. The front-end communicates exclusively with the back-end.

Tier 2: The application layer consists of a Node.js/Express.js server exposing stateless API endpoints. These endpoints will allow users operating on the client layer to interact with our system, including but not limited to: authentication, recommendations, email notifications, uploading images, and managing profiles. The application will also communicate with any additional service modules that are deployed separately to this layer, listed under additional services.
 
Tier 3: The data layer uses a relational database - MySQL or PostgreSQL - to store data in tables. This layer also includes Google Cloud Storage for storing images to prevent database bloat.

Additional services: Authentication service, recommendation algorithm, email notification service, and image upload service. These services communicate with the application layer through internal APIs, allowing for the implementation of specialized functionality, such as concurrent and asynchronous tasks/polling.

## Figure 1 System Architecture
<img width="914" height="664" alt="image" src="https://github.com/user-attachments/assets/c1dc8402-6aa2-4e24-b7cc-3d19e7519507" />
## Rationale
Rationale
Any data-oriented application must be designed with the following critical non-functional requirements in mind: reliability, maintainability, scalability, and performance. This design was carefully chosen to satisfy each of these core requirements.

Our team chose to use a more modular, tiered architecture instead of a monolithic application. This separates concerns properly and has many advantages. In the front-end, components can be developed, tested, and composed atomically. Failures with specific services can be fault-tolerant, rather than panicking the entire application system. Modularity also allows for scaling specific services independently depending on needs. A modular architecture is better suited to Paw Match’s specific requirements and generally follows better modern software design practices, aligning with desirable non-functional characteristics. 

Frontend (React.js) At the client layer, we will employ test-driven development to ensure reliability and maintainability of our frontend application. Using React.js, a declarative framework that utilizes hooks and composable components, will greatly reduce the amount of repetitive work needed compared with plain HTML/JS/CSS. Overall, React.js was chosen to as a convenient, industry-standard frontend development framework that will also meet our standards.

Backend (RESTful API) At the application layer, a stateless API is the industry standard and enables targeted horizontal autoscaling without wasting cloud computing resources. It also improves reliability by eliminating session dependencies, benefitting the team by making the development process easier to reason about. Our chosen design contributes scalability, reliability, and performance to our system.

Database (Relational) At the data layer, using a relational database ensures data integrity and efficient queries when dealing with many-to-many and many-to-one relationships. We decided to use a relational database over a document based, NoSQL database due to the nature of our data model being more distributed as opposed to a naturally atomic “document” paradigm. From our additional services, using image storage in GCS keeps database queries optimal and reduces data query response times, which improves performance.

# Functional Area Detail (components/modules)
Paw Match has 5 core functional areas, and the details for each area are listed below. The core functional areas are:
- User Onboarding
- Animal Discovery and Filtering 
- Admin Dashboard 
- Recommendation System
- Engagement and Communications
- User Onboarding

## Approach
User onboarding will begin with a landing page, where users will be directed to create an account or sign in. Selecting “Create an Account” will take a user to an account creation page where they will be prompted for necessary information for their profile - email, password, name, and date of birth. Once an account has been created, they will be redirected to a dedicated login screen, something an existing user could have also reached by pressing the “Sign In” button on the landing page.

On this login screen, the user will first be asked for core credentials - their email and password. After they hit “Sign In,” the system will authenticate them by checking if what they entered matches with what’s been stored in the system’s database.  In the event a user cannot remember their credentials, there will also be a “Forgot Password?” button that sends a password reset link to the email the user enters if it can be found in the database. Upon opening this link, the user will be prompted to enter a new password twice, and after hitting “Change Password,” the system will update to reflect the new information. Also on this screen will be another “Create an Account” prompt so a new user does not have to navigate back to the initial landing page.

After signing in, first-time adopters will be guided through a profile creation process where they will specify their adoption preferences in a step-by-step format. This profile plays into the “dating app” portion of Paw Match and will affect what pets’ profiles they see. Existing users will be able to edit these preferences as well as their account information via a settings option from a home page after logging in. From this home page, users will also be able to begin matching with new pets, as well as view their existing matches.

Role-based branching will also be supported. While adopters proceed with the regular preference-building/matching flow described previously, shelter staff will be redirected to an admin-specific pathway after login. This ensures each user type is routed into the correct experience for them and allow for a clear approach from landing to login to onboarding.

## Onboarding Technologies
User onboarding in Paw Match will be implemented with React on the frontend and Google Cloud on the backend. The initial landing, account creation, login, settings, and matching pages will all be built as React components with the React Router routing library used to navigate from page to page. Form handling will be handled by React Hook Form for user information, and validation to ensure that fields like email and passwords are in the correct format will be done by Zod before any data is sent to the backend. Styling will be done via standard CSS.
Authentication itself will be handled via Google Cloud services, specifically Firebase Authentication. The React frontend will call the Firebase Authentication SDK to create users, sign them in with the email and password stored in the system’s database, and trigger the “Forgot Password?” flow which sends password reset emails. Once a user has been authenticated, they are provided with their own unique identifier that is used as a key for their profile. This UID removes the need for any password hashing and email delivery logic as these are done through Firebase itself.

Users’ profiles, personal information, and adoption preferences collected during onboarding will be stored in a relational database, most likely Cloud SQL. A backend written in Node.js and deployed to Cloud Run will have REST endpoints that the React client can call after a user has been authenticated. These endpoints will be in charge of verifying the user’s Firebase UID, performing validation on the user’s information, and performing CRUD operations in the database. The stored data collected during the onboarding process will also be used in the matching algorithm when the system is considering what pets to recommend to a potential adopter.

All communication between frontend and backend is performed over HTTPS. The UID tokens issued by Firebase will be validated on the backend using the Firebase Admin SDK. Both of these technologies will prevent unauthorized users from accessing or modifying profile data. Additionally, any CRUD operations that cause permanent or semi-permanent changes such as the updating of a password or the deletion of a user’s account will require reauthentication according to Firebase’s built-in security model.

### Figure 3
<img width="937" height="842" alt="image" src="https://github.com/user-attachments/assets/5c44e063-f95c-4933-b657-f6e24c356df3" />

### Figure 2
<img width="853" height="1017" alt="image" src="https://github.com/user-attachments/assets/16a25ed9-1b7a-4807-9b49-be94e02ee1a1" />

# Animal Discovery and Filter
## Approach
The animal discovery functional area focuses on allowing the user to browse the database of pets by shelter, or as a comprehensive list of pets from all shelters. The user will also be able to filter the pets out by a series of attributes or characteristics predetermined by the app. The filter page will allow the user to search for a pet based on their sex, breed (if applicable), species, special accommodations, and age range. On the same page, the user will also be able to select from the listed available shelters or leave them unchecked to display a list of all pets.   
Proposed Technologies for Animal Discovery and Filtering

In terms of the front end aspect of this functional area, a responsive and interactive user interface will be created using a REACT application. When the user chooses a shelter or filter, REACT components are used to trigger an event handler on the express server. As new data is retrieved from the server, the user interface continuously updates. The front end also handles invalid user input by displaying error messages for empty or invalid shelters. 

The backend of this focus area will be based on a RESTful API and Express server. The REST API will be responsible for the communication of the web app and the server through the CRUD operations related to the API endpoints. The Express server will be responsible for facilitating communication between the datastore and the web application. It will send the queried results of the filtered pets back to the user.  

Both the filter and browse functionalities will communicate with the Express server by using the MySQL Node.js library. The server will call the methods from the library to perform the necessary CRUD operations in conjunction with the API endpoints. The database will then send back the results to the server to process and return to the React application. 

## Animal Discovery and Filter Processes
The breakdown of the viewing of all pets based on the presence or absence of a selected shelter is depicted below:
View pets by shelter 
Front End: Users will be prompted to pick a shelter to view, or to view all shelters. Once selected, a REACT state update using a hook triggers a button handler or effect to send to the backend.  
Once shelter is selected: 

Front End: The REACT app will send an HTTP request to a similar API endpoint to GET /all-pets/shelter_id.
Backend: The Express server receives the request from the app. The server then connects with the datastore to retrieve all pets with the associated shelter id’s through a query. Once the datastore sends the query results, the server will jsonify the response to prepare for sendoff back to the application. 

Front End: Once the response is received, the list of pets associated with the shelter along with the filter is rendered onto a new page.  
Display all pets:
Front End: The REACT app will send an HTTP request to a similar API endpoint to GET /all-pets. 
Backend: The Express server will receive the API request and create a query to the Datastore database using the read operation from the API’s CRUD operations. All pets will be returned to the server. The backend will then jsonify the returned query to prepare the response to send back to the React app. 
Front End: The response will be received and then rendered onto a new page and displayed on the UI.  

### Figure 4
<img width="1103" height="536" alt="image" src="https://github.com/user-attachments/assets/f0eb219c-64e0-4e49-ada4-70b6fb202d02" />

### FIGURE 5
<img width="1068" height="560" alt="image" src="https://github.com/user-attachments/assets/e215963f-2fcf-40e8-b3ec-fd73356b90bc" />

# Admin Dashboard

### Figure 6. Admin Dashboard Flow
<img width="1003" height="991" alt="image" src="https://github.com/user-attachments/assets/5b51d5f5-98ac-486d-9bf6-50ab2701266a" />

The Admin Dashboard is the part of the system meant for shelter staff to handle everything related to animal management. This includes adding new animals, updating their information, removing old pets that were adopted or no longer available for adoption, and keeping the pet list accurate for users. The dashboard will be built using React, mainly because it makes form handling easy and lets us reuse some variables for things like input fields, tables, and image previews. Staff will log in through a secure form, and once authenticated, they will be able to use features such as “Add Animal,” “Edit Animal,” and “Manage Availability.” Each action will communicate with the backend through REST API endpoints (GET, POST, PUT, DELETE). All animal data will be stored in a MySQL database, where tables will hold fields like name, age, breed, weight, vaccination notes, and adoption status. Images uploaded by shelters will be stored in Google Cloud Storage, and the backend will save the image URL into MySQL so the frontend can display it. This setup keeps the admin experience simple while still allowing full control over what appears in the user-facing app.
React will handle the dashboard’s state by using basic hooks, which basically help the page remember things like the data in each form field or which animal the admin is currently editing. The forms will also check that the required information is filled in (like name or age) before anything gets sent to the backend. On the backend side, the system will double-check that the person using the dashboard is actually logged in by verifying their login token, and then it will update the MySQL database when the admin adds or edits an animal. When the admin uploads a picture, the backend will send that file to GCS and then save the link to it in the database. Figure 1 represents this flow in a simple way: the admin logs in, React sends requests to the backend, the backend queries MySQL for the animal info, and the images get stored in cloud storage so they can show up in the app. This setup keeps everything organized and helps make sure that the animal details that users see always match what the shelter staff has entered.

To support the Admin Dashboard, our team is planning to use a MySQL database to store all of the structured animal information. Since each pet listing needs consistent fields like name, age, breed, and status, having a relational table makes it easy for the dashboard to reliably pull and update the data. Using MySQL also helps keep things organized as the shelter adds more animals over time.

MySQL Animal Table: 
```SQL
animal_id     INT AUTO_INCREMENT PRIMARY KEY
name          VARCHAR(255)
age           INT
breed         VARCHAR(255)
description   TEXT
status        VARCHAR(50)   -- available, pending, adopted
image_url     VARCHAR(255)
```

On the backend side, the dashboard will interact with a small set of API routes that handle the basic CRUD operations. These routes cover adding a new animal, retrieving the current list, updating an existing profile, and removing a pet once it’s adopted. The admin dashboard will send requests to these endpoints whenever staff submit or edit a form. Images will be uploaded separately to Google Cloud Storage, and the stored image link will be saved in MySQL so the pet card can display correctly.
Backend API Endpoints: 
```
POST   /admin/addAnimal
GET    /admin/getAnimals
PUT    /admin/updateAnimal/:id
DELETE /admin/deleteAnimal/:id
```

# Recommendation System
Creating a recommendation system can be thought of as a data-intensive feature, depending on the level of scalability required. In this section, I will define the problem, propose architecture design and implementation decisions, and touch on scalability.

First, define the problem:
- We have a user base with 2 subsets, admins and adopters
- Admins create profiles, adopters browse
- We want: fill the adopters’ personalized queues with profiles that best fit their preferences
- Given an adopter user A, give me the next N animal profiles to show in a queue.
- Since the recommendation system is mostly one-way interactions, we will not be using a stable matching algorithm like [Gale-Shapley](https://en.wikipedia.org/wiki/Gale%E2%80%93Shapley_algorithm).

## Data Persistence
To achieve this, we first establish a few tables in our database: profiles, interactions, users. Our profiles table will be updated by admins who create and manage animal profiles. Our users table will contain all of our users, including admins and adopters. Finally, our interactions table will record actions taken by users on their swipe queue.

There’s a few considerations here, when designing this specific system. Let’s walk through a typical user flow: (1) user logs in and navigates to their recommended queue page. At this point, the application must serve up N profiles that are personalized to the user’s criteria, which are either declared or learned. (2) If the user performs 5 actions on 5 profiles, then refreshes the page, the page should not show those 5 profiles repeatedly. (3) When the user reaches N actions on N profiles, the page should produce the next N batch to show with no repeats.
Logic, Algorithm, and API

Using our proposed database design above (profiles, interactions, users), we can create a simple version that satisfies the criteria above. In our backend (and later extensible to its own microservice), we can create a new endpoint that fetches ?limit=N rows from profile where the profile is active, the user hasn’t interacted with it (no row exists in interactions ), and the profile meets the user’s criteria. This satisfies (1) serving N profiles (2) no repeats and (3) upon request, call the endpoint again to serve the next batch.

When considering the question of declared or learned preferences, we see by example that often social media apps ask for users to declare categories of topics or interests that they like the most. Afterwards, they learn from the user. When we study the Hinge dating app, we know that Hinge allows users to customize their queue using a set of preferences (appearance, height, location).
For Paw Match, we will implement a system similar to Hinge/Tinder with filters [4] instead of statistical learning. Users will be able to set location, animal type, dog breed, age, dispositions and the queue service endpoint will only return profile rows that match the user’s set criteria. Since we will only be allowing one set of preferences, preferences will be saved in the user’s database, as columns instead of a new table.
Hinge users may know that when a user has exhausted all possible profiles that match their criteria, the app allows them to restart the queue as if they never interacted with any profile before. To achieve this in our app, we can let users restart and then clear all rows in interactions for them.

## Geographical Considerations
Our application should include a location-based filter, since from a user standpoint, it’s not feasible for a shelter in California to send a dog to an adopter in New Jersey. Thus, Geolocation is a critical component of our app and opens up a whole new set of challenges, particularly in fetching N users for a queue. For each profile, we will store longitude and latitude coordinates. The naive approach would be to calculate a distance for every profile. With M profiles and a growing user base, this becomes computationally unfeasible if we want to maintain usability, as each call would require calculating distance from our 1 requesting user and M profiles. To solve this, we create a rectangular coordinate bound around the user, then only compute the distance for those results. One possible advanced optimization, if the app scales beyond 100K users, would be to copy Tinder’s approach in geo-sharding by region [5], which would cut down on data fetching time significantly as queries are only limited to that one region.

### Figure 7. System Architecture Diagram (Recommendations)
<img width="779" height="1047" alt="image" src="https://github.com/user-attachments/assets/e7fe3232-1108-461d-96f1-353b59fe254d" />

Outstanding questions include: specific implementation details of helper SQL extensions like[ PostGIS](https://postgis.net/) for location data, and whether it would be appropriate to use this for our use case. For collecting user/admin location data, we have to determine if there’s a reliable way to do so using existing libraries instead of building the input validator, storage, etc, from scratch.
The architecture is modeled after existing, proven applications that have scaled to millions of users around the world. The database schema proposed for recommendations is implementable, utilizes common SQL queries (JOIN), and takes geolocation into consideration. Some uncertainty exists with caching strategies, but it is likely only required for performance optimizations rather than core functionality. This preliminary design provides a solid, extendable foundation for implementing this functional area of a recommendation system across the tech stack.

## Engagement and Communication
The Engagement and Communication area focuses on sustained interaction between adopters, shelters, and the system itself. The design includes four main subcomponents: email notifications, user email settings and communication preferences, viewing the feed of animal posts, and saving or favoriting behaviors. Together, these components support the core adoption workflow and help users remain informed and connected.
Email Notifications
Email notifications include adoption status updates, new animal matches, reminders, and alerts when a saved animal changes availability.
The notification system will use a simple SQL-based jobs table. Whenever a relevant event occurs in the system, such as a saved animal changing status or a new match becoming available, the backend inserts a job into the NotificationsJobs table. A lightweight Notification Service periodically polls this table, processes outstanding jobs, sends emails through a transactional provider, and removes completed rows.

### Figure 8
<img width="989" height="210" alt="image" src="https://github.com/user-attachments/assets/93b516fc-ed89-4c1b-bf9b-e2f6ad95199c" />

# Email Settings and Communication Preferences
Users must be able to customize how often they receive notifications and which categories of communications they want to receive. This includes adoption status updates, new matches, animal availability changes, and periodic reminders.
Settings will be stored in a CommunicationPreferences table. The Notification Service will query this table before sending any email.
Users will also have the option to control how frequently they receive notification emails through the digest_frequency setting, which already appears in the CommunicationPreferences table. When a user selects "daily" or "weekly," notification events are still inserted into the NotificationJobs table but are not sent immediately. Instead, the Notification Service groups these pending events and sends a consolidated digest email on a scheduled interval.
The settings interface will be accessible through the user account menu. The front end will interact with a REST API that utilizes GET and PUT endpoints for communication preferences.

### Figure 9. Communication settings model

| Field              | Type                                      | Description                                   |
|-------------------|-------------------------------------------|-----------------------------------------------|
| user_id            | UUID                                       | Identifies the user                            |
| adoption_updates   | boolean                                    | Receive adoption progress emails               |
| new_match_alerts   | boolean                                    | Receive new match notifications                |
| saved_animal_updates | boolean                                  | Availability changes                           |
| reminders          | boolean                                    | Reminders (for example to respond to a pending message) |
| digest_frequency   | enum(immediately, daily, weekly, monthly, none) | Frequency of summary digests               |
| digest_last_sent   | datetime | Tracks when the last digest was sent to the user |
| created at | datetime | Tracks when the preference table has been set up |
| updated_at    | datetime | Tracks when the user last updated their preferences |

# Viewing Feed of Animal Posts
The Animal Feed provides a chronological list of animal-related posts that users can browse in order to stay informed about new or updated pets. This feed supports overall engagement by giving adopters a simple way to see recently added animals, important updates from shelters, or posts that match their interests.
The feed will be implemented as a basic list view that loads a fixed number of recent posts when the user visits the page. The system retrieves the most recent posts from the database, sorted by timestamp, and returns them in a single response.
The content includes newly added animals, changes to animal status, and optional shelter updates. Posts will be stored in an AnimalPosts table, which includes a reference to the associated animal, a timestamp, a short description, and optional media. The front end will format these posts into a simple vertical feed similar to a news or activity log.

### Figure 10. Component model for the Animal Feed subsystem

| Component            | Responsibility                                                                 | Input            | Output                          |
|---------------------|----------------------------------------------------------------------------------|------------------|----------------------------------|
| FeedController       | Receives the user request and passes it to the service layer.                    | HTTP GET request | JSON list of posts               |
| FeedService          | Applies basic rules such as sorting by timestamp and limiting to the most recent posts | Queries for recent posts | Sorted list of standardized feed items |
| AnimalPostRepository | Retrieves posts using SQL queries                                                | SQL query         | AnimalPost objects               |
| AnimalPost Model     | Standardizes each post into a consistent format                                  | Data row from database | Structured post used by UI   |
| FeedView             | Renders the posts as a clean list for the user                                   | JSON list of posts | User visible feed                |

### Figure 11. Animal Feed Data Model

Shelters may post updates on their profiles. The updates are stored in shelter_posts table and are added to the feed table.

### Figure 12. Shelter Posts Data Model

| Field        | Type        | Description                                                     |
|--------------|-------------|-----------------------------------------------------------------|
| post_id      | UUID        | Unique identifier for the shelter post                          |
| shelter_id   | UUID        | Shelter that created the post                                   |
| pet_id       | UUID        | Related animal, if the post is associated with a specific pet   |
| post_type    | varchar(30) | Category of post (e.g., general, adoption update, event)        |
| post_title   | varchar(255)| Title of the post                                               |
| post_body    | text        | Main content of the post                                        |
| published_at | timestamp   | Time the post was published                                     |
| created_at   | timestamp   | Time the post record was created                                |
| updated_at   | timestamp   | Time the post was last updated                                  |


## Feed Event Triggers

The following shelter actions automatically create entries in the activity feed (`feed_events` table):

| Action | `event_type` |
|---|---|
| Shelter admin creates a pet | `new_pet` |
| Pet status updated to **adopted** | `adoption_event` |
| Pet status updated to **available** | `status_change` |
| Shelter post published (on create or via publish patch) | `shelter_post` |

Adopter actions (favoriting, following a shelter) do **not** appear in the feed. Shelter creation does **not** appear in the feed.

Each event stores a `payload` JSON column with `{ title, body, primaryPhotoUrl }` used by the frontend feed display.

Feed event creation is fire-and-forget — a failure to write the event never breaks the primary action (pet creation, status update, etc.).


# Saving and Favoring Behavior
Users can save animals to review them later. Saved animals directly influence notifications, recommendations, and the feed.
The system includes a favorited_animals table that links a user to one or more animals. When a saved animal changes status (for example, adoption pending or no longer available), an event is published to trigger a notification. The recommendation feed will have a special icon to indicate the news item is about a favored animal.
The interface provides a Save button on animal detail views. Saved animals appear on a personalized Saved tab accessible from the main navigation.

### Figure 13. Saved animals data model.

| Field       | Type        | Description                                                     |
|-------------|-------------|-----------------------------------------------------------------|
| id          | UUID        | Unique identifier for the animal post                          |
| event_type  | varchar(50) | Type of event represented (e.g., adoption, update, milestone) |
| shelter_id  | UUID        | Shelter associated with the post                               |
| pet_id      | UUID        | Animal associated with the post (nullable)                     |
| post_id     | UUID        | Related post identifier for linking to other feed items        |
| payload     | JSON        | Additional structured data related to the post                 |
| created_at  | timestamp   | Time the post was created                                      |

Similarly, the shelter_follows table tracks which shelters a user is following. This feature will enable the feed to only display the updates for shelters the user is interested in.

### Figure 14. Shelter Follows Table.

| Field      | Type      | Description                                   |
|------------|-----------|-----------------------------------------------|
| user_id    | UUID      | User who is following the shelter             |
| shelter_id | UUID      | Shelter being followed                        |
| created_at | timestamp | Time the follow relationship was created      |


