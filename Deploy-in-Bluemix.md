## What you'll need:

* a valid IBM Bluemix ID
* https://console.ng.bluemix.net/registration/

[![Deploy to Bluemix](https://bluemix.net/deploy/button.png)](https://bluemix.net/deploy?repository=https://github.com/alientronics/tpms-dashboard)

## Deploying Manually:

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
 * Deploy script:
  ```
#!/bin/bash
cf create-service cleardb spark mysql-db
cf push "${CF_APP}"
  ```
* Run this deploy stage. 
* Done!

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

