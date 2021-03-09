There are two separate workflows that are integral to the maintenance and deployment of the Application which are both handled by Github Actions.

## Testing Pipeline

This pipeline is straightforward but very important. This simply clones in the application and runs docker-compose similar to a real-world developer. It then runs the tests via the integrated test runner provided by Django. This workflow occurs on any non-master branch, and passing the workflow is a requirement for any code to be merged into master.

## Deployment Pipeline

This pipeline deploys the code to a production environment and it occurs whenever the application is given a version tag. The steps taken by the workflow are as follows:

* A new docker image is created with the new tag. The workflow authenticates with the AWS ECR to push the new image there.
* The workflow then authenticates with ECS and pulls in a pre-defined task definition that prepares persistent members (S3 and database) for any migrations and changes of assets.
* Once this one-shot task is complete, the service updates the web service with the new version of the image.
* Finally, once the application is running correctly, the cache of the Cloudfront provider is invalidated so that any CSS / JS files that have been modified will be correctly retrieved via the CDN.

Extreme care has been taken to ensure that only the bare minimum privileges have been granted to this workflow, specifically:
* The workflow does not have the rights that the various ECS tasks have, only the permissions to pass the required roles to those tasks.
* The workflow can really only authenticate and update the secret santa image, as well as update the ECS service.
