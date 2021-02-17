## Data Model

In order to establish how the application should function, it is important first to establish a definition for the data that is passed through the system. Since a relational database will serve as the sole persistence layer of the application, an Entity Relationship Diagram is essential as the starting point for development. This is initial proposed scheme:

![](https://raw.githubusercontent.com/redbrickhut/secret_santa/master/docs/technical_diagrams/entity_relationship_diagram.png)

Care has been taken to ensure that data can be updated and read according to the user experience outlined in the wireframes above. 

Now that the data model has been established, the flow of data can be established. Firstly, the login loop is shown below. This check is performed on access to **any** page on the website:

![](https://raw.githubusercontent.com/redbrickhut/secret_santa/master/docs/technical_diagrams/login_dataflow.png)

When a user creates an event, here is the high-level overview of the processes that occur:

![](https://raw.githubusercontent.com/redbrickhut/secret_santa/master/docs/technical_diagrams/event_creation.png)

And finally, when the creator of an event decided to confirm an event, the following events happen:

![](https://raw.githubusercontent.com/redbrickhut/secret_santa/master/docs/technical_diagrams/event_confirmation.png)
