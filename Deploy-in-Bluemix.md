## What you'll need:

* a valid IBM Bluemix ID
* https://console.ng.bluemix.net/registration/

## Deploying:

### Create a new project
* https://hub.jazz.net/create
* Link the project to your github account
* Select your repository {myuser}/tpms-dashboard
* change the project name to avoid host conflicts, eg. tpms-myuser
* check all option:
 * Private Project
 * Add features for Scrum development
 * Make this a Bluemix Project

### Create a new pipeline
* https://hub.jazz.net/pipeline/{myuser}/{tpms-myuser}/config/stage/new
* Input Setting:
 * Input Type: SCM Repository (default)
 * Git URL: {myuser}/tpms-dashboard (default)
 * Branch: master (default)
* Jobs:
 * Deploy Job (Implementar)
 * Deploy Type: Cloud Foundry (default)
 * Destination: IBM Bluemix US South (default)
 * Organization: {myuser} (default)
 * Space: dev (default)
 * App Name: {tpms-myuser} (default)
 * Deploy script: (default)
  ```
#!/bin/bash
cf push "${CF_APP}"
  ```
* Run this deploy stage. 
 * It's going to fail, because there's no mysql-db service

### Create a ClearDB service
* https://console.ng.bluemix.net/catalog/cleardb-mysql-database/
 * Space: dev (default)
 * App: {tpms-myuser}
 * Service name: mysql-db
 * Plan: SparkDB (default)

### Dashboard

Now you can manage you app at Bluemix Dashboard
* https://console.ng.bluemix.net/
* Go to your app overview and click Start
* Done!

### Tips

You can code and debug your project here:
* https://hub.jazz.net/project/{myuser}/{tpms-myuser}/code
* documentation: https://hub.jazz.net/docs/edit/

Hub Jazz Documentation
* https://hub.jazz.net/docs

Bluemix Documentation
* https://www.ng.bluemix.net/docs

