### Login Screen

![](docs/wireframes/Login%20Screen.png)

This screen will appear if the user has not authenticated and attempts to view any page in the domain. The two options are to log in or sign up.

### Create Account

![](docs/wireframes/Create%20Account.png)

This screen takes the user through the process of registering for Secret Santa. This is the page that a user will be directed towards if they've been invited by email as well.

### Edit Profile

![](docs/wireframes/Edit%20Profile.png)

If the user wishes to change their profile picture or display name, they can do so via this page.

### Landing Page

![](docs/wireframes/Landing%20Page.png)

This is the page that gets loaded once the user is successfully logged in. It serves as the main index of the site.

### My Events

![](docs/wireframes/Event%20List%20View.png)

Any events that the user has created or been invited to will appear here.

### Create New Event

![](docs/wireframes/Create%20Event.png)

This is where a user can create a new event by specifying a name, description and time. They can also specify participants via email. If the email is already associated with an account, the user will be automatically added to the event, otherwise they will be invited via email to join. The creator can edit the event as many times as they like, however once the event has been set, no further changes will be possible.

### View Event

![](docs/wireframes/Event%20View.png)

This is where all users can view events, and what they will see will vary on the current state of the event, designated by the status window section. The status windows could resemble any one of the following:

![](docs/wireframes/Status%20Windows.png)

![](docs/wireframes/Status%20Windows%20(2).png)

#### Event Phases

* Pre-Confirmed: If the user did not create the event, they will simply be informed to check back another time.

* Pre-Confirmed (Owner): If the owner views this section during this phase, they will have the option to edit or confirm the event, the latter of which will move the event onto the next phase.

* Gifting Phase: Users will be given a link to another page where they can choose their gift for their recipient.

* Post-Gifting Phase: Users will be given a countdown timer for when the event is due to begin.

* Reveal Phase: Users will be able to view an animation of the present being opened when they click on it.

* Post-Reveal Phase: The user can now see the gifts that others have received, and who turned out to be a grinch.

### Gifting Page

![](docs/wireframes/Gift%20Giving.png)

This window, linked from the event view page, allows the user to select an emoji and write a personalized message to their recipient. This is a one shot window, once the user has selected their present there's no taking it back!

## Data Model

In order to establish how the application should function, it is important first to establish a definition for the data that is passed through the system. Since a relational database will serve as the sole persistence layer of the application, an Entity Relationship Diagram is essential as the starting point for development. This is initial proposed scheme:

![](docs/technical_diagrams/entity_relationship_diagram.png)

Care has been taken to ensure that data can be updated and read according to the user experience outlined in the wireframes above. 

Now that the data model has been established, the flow of data can be established. Firstly, the login loop is shown below. This check is performed on access to **any** page on the website:

![](docs/technical_diagrams/login_dataflow.png)

When a user creates an event, here is the high-level overview of the processes that occur:

![](docs/technical_diagrams/event_creation.png)

And finally, when the creator of an event decided to confirm an event, the following events happen:

![](docs/technical_diagrams/event_confirmation.png)
