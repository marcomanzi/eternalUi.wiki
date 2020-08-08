# Eternal UI
Write your Rich web application once, always use the latest technologies without changing your definition

## Why it was created
Born to simplify the development of Business Web Apps. Based on Vaadin but enriched with a DSL to avoid using directly Vaadin but just define page structure, and functions that will be called when the page will be interacted with.

I want to enhance the development on Web for Java developers by removing totally the need to worry about click, refresh of pages, connection between the frontend and the backed.

Eternal UI handle the refresh of a domain object in your code that is connected to the UI though naming convention. 
* An Input with an id 'username', will be connected to a 'username' field of a data class for the page that you are defining.
* A button with id 'login' will react with a function 'loginClicked(pageDomain)' that is defined in your code. 
* A grid 'users' will have items fetched from a data provider returned from a function called 'usersDataProvider'

## Check the example of the different features:
* install Java 11, maven 3.6.1 (tested with this but it should work also with 3+ in general I think)
* clone the project
* launch the prepare-project.sh script
* launch mvn spring-boot:run 
* navigate to localhost:8082
* play with the UI, read the code, write me if you need some explanation (I need this, this project is in early stage and I would love to have some feedback)



