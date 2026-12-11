# Deploy my hello-api app in Azure App Services

**Certification:** AZ-104   
**Date completed:** 2026-12-11  

## Scenario

> I've created my small server app hello-api, stored the code in a github repository, which has [half a CI/CD pipeline](../../../GitHub/2026-11-13%20Add%20GitHub%20Actions%20Build%20Workflow%20for%20hello-api), since it uses github actions to build the app as a Docker container and publish it on the Github Container Registry, without deploying further, so that a running instance won't produce costs. I also deployed the app as an [Acure Container Instance](../2026-11-12%20Azure%20Container%20Instances%20setup/), and now I want to deploy it in an Azure App Service.


## What I Did

Azure App Services are an PaaS offering where you as the customer don't even have to work with Docker containers. My hello-api server app is in Python, so I set up the App Service as a Python app.

![](./screenshots/hello_api_webapp_main_overview.jpg)

I created a separate staging deployment slot:

![](./screenshots/hello_api_webapp_deployment_slots.jpg)

And set up the deplyoment in this slot from my public github repository:

![](./screenshots/hello_api_wepapp_staging_slot_deployment_center.jpg)

The deployment went thrgouh without issues, even thoug the repository's code is focused on being built as a Docker container. But I did set up the App Service runtime stack to Python 3.14 so it worked out fine.

I also addded a custom domain for both stages so that the URL looks prettier:

![](./screenshots/deployed_app_staging.jpg)

Now that the app runs smoothly on staging, the next step is to swap it with the production slot:

![](./screenshots/slot_spaw.jpg)

This swap is a standard procedure to make sure that there is minimal downtime. The new deployment is set with the production slot settings, and when it's warmed up and running, the actual swap is done. So we don't have to cold (re-)start a production app.

Now after the swap also the production slot works fine:

![](./screenshots/deployed_app_production.jpg)

Now I have a deployment of the server app to the Azure App Service. I did not have to work with anything like Docker. And this PaaS Service has also things like auto-scaling, so for certain use cases it might be the right choice.

