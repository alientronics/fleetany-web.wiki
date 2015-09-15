## What you'll need:

* a valid IBM Bluemix ID

## Deploying:

* Create a new project
 * https://hub.jazz.net/create
 * Link the project to your github account
 * Select your repository {myuser}/tpms-dashboard
 * change the project name to avoid host conflicts, eg. tpms-myuser
 * check all option:
  * Private Project
  * Add features for Scrum development
  * Make this a Bluemix Project
* Create a new pipeline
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
* Run this deploy stage
* Create a ClearDB service named mysql-db
 * https://console.ng.bluemix.net/catalog/cleardb-mysql-database/