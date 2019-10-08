Setup!

A quick planning session brought us to our first task: mobbing the setup of our tech stack. 

* Rails 
* PostgreSQL with ActiveRecord
* Simplecov
* Rubocop
* Travis CI
* Hosting on Heroku

After setting up coverage and code quality, we broke into pairs to investigate Heroku and Travis CI. 

We got Travis working after finding out how to instruct the system to create our test database before builds. 

Deployment to Heroku:

We deployed to localhost first, to check Rails functionality, then created a Heroku account and a new Github branch. In config/routes.rb, added root ‘posts#index’, and committed and pushed to this branch. We ran:

* $git push heroku master
* $heroku run rails db:migrate
* $heroku open => opens https://serene-oasis-58904.herokuapp.com/

Heroku showed error: “The page you were looking for doesn't exist.” We merged the branch to master, pulled from master to local and repeated the push to Heroku. This time the page displayed the New post link as expected - i.e. code must be added to master in order for it to deploy to Heroku.
