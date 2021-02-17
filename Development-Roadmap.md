## 1. Initial Phase

It's important before I begin on the assignment that everything listed in this section is set up before beginning any actual coding of the assignment.

### Handling Environments

- Thankfully Django handles setting up test databases, meaning that I don't have to customize a testing environment per se.
- In order to achieve something similar to what I have in Flask, I can set the settings in the default settings file that applies to every environment, and then create additional files for each environment that I want to manage. I can then modify existing or add new setting variables as appropriate. The link below outlines this

[SplitSettings - Django](https://code.djangoproject.com/wiki/SplitSettings)

### Storing Content

Django has a preexisting convention for storing static files locally on the system. However, for production, I can use the Django-storages module (see below). It seems to tick the following boxes for me:

- I can have multiple S3 buckets that I draw from. I can configure a default location in the settings file and additionally create my own objects that override this behavior. This is great because I'm tempted to use 2 buckets.
- I can also automatically create signed URLs via CloudFront.
- It seems that I don't have to specify SDK variables as well, and rely on role credentials instead
- Therefore it seems feasible that I can have two buckets, one for storing signed content (profile, event, and emoji pics) and the other for static content (JS/CSS/static images).

[Amazon S3 - django-storages 1.11.1 documentation](https://django-storages.readthedocs.io/en/latest/backends/amazon-S3.html)

### Project Structure

A lot of Django's directories are convention, however, I need to consider where my files go. In addition to the standard files I will also have:

- A folder called static, which in turn will have directories for CSS, JS, and images. These images comprise assets such as background images, and placeholder profiles, and event pictures.
- A folder called assets which in turn will contain profile pictures, event pictures, and emoji pictures.

### Testing

Thankfully, testing seems to be a much more streamlined process.

- Test databases are automatically set up and torn down. I can override this behavior if I want to, however, I probably won't. I can configure this database in the `DATABASE` variable.

[Writing and running tests | Django documentation | Django](https://docs.djangoproject.com/en/3.1/topics/testing/overview/)

- Tests can expose useful things, such as which template is being rendered, and what context information is being passed into it.

[Testing tools | Django documentation | Django](https://docs.djangoproject.com/en/3.1/topics/testing/tools/)

### Seeding Data and CLI Commands

Another thing that could be managed in Flask was custom CLI commands that could perform operations like resetting the database and adding seeded data. This can be achieved in Django through the use of fixtures:

[How to Provide Test Fixtures for Django Models in Pytest - Real Python](https://realpython.com/django-pytest-fixtures/#creating-django-fixtures)

### Docker Integration

As it is a requirement for the assignment I should also set up my docker and docker-compose files for this phase.

### CI / CD

There are a few things I should also set up on the deployment side of things

- Create a single instance environment in elastic beanstalk for staging purposes. This will have to include a Postgres instance somewhere else as well. I'll also need 2 buckets to house the staging environment assets.
- For any changes made to the code base and pushed to GitHub, I should do the standard running of testing and format checks on any push to a feature branch.
- If I merge to master and include a version number, I should create a new application in elastic beanstalk via the AWS cli. I should then also deploy it to a staging environment.
- I will need to come up with a strategy for syncing my local files with the desired s3 bucket (possibly `aws s3 sync`?)

## 2. Functional Phase

This phase will be developed after the completion of Phase 1. This phase will ensure that the application behaves correctly and that all lower-level units are covered with tests. 

## 3. Presentation Phase

This phase will optimize the HTML templates being used, as well as utilize Bootstrap to create the CSS and JS static content for the website.

## 4. Front End Testing and Cleanup

This phase will get the assignment ready for submission. This will contain tasks such as preparing the end-of-term presentation, load testing the application, and any other tasks that got missed in the previous phases.