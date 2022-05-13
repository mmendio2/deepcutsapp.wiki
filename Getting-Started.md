## Cloning and Dependencies 
Clone the project in whatever way you see fit. CD into the front_end and run
```
npm install
```
to install all project dependencies located in the project.json. 

You shouldn't need to touch the api back-end, as that should run fine using the remote back-end.

Run
```
npm start
```

to start the localhost for testing purposes.

## Environmental Variables
Variables for the database connection are hidden (for obvious reasons). You shouldn't need them to make changes to the front end. The maintenance team and any other team members should have access to the heroku dashboard, in which they can see the env variables.

## Problems
If a problem arises with the database, try
```
cd api
heroku restart
```
to restart the heroku backend.