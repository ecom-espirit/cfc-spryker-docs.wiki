## Range of functions
FirstSpirit Connect for Commerce (CFC) is a generic solution to integrate e-commerce systems into FirstSpirit and enables editors to do the following:

* Creating native shop content with FirstSpirit
* Access to product and category information
* Display shop elements and editorial content in the FirstSpirit preview simultaneously

This project is a reference implementation of the necessary extensions for [Spryker](https://spryker.com/) to allow the usage with CFC.
It has been developed for and tested with the Spryker shop version 202307.0.

For more information about Connect for Commerce, see [the documentation](https://docs.e-spirit.com/ecom/fsconnect-com/FirstSpirit_Connect_for_Commerce_Documentation_EN.html).

## Architecture
![image](https://github.com/ecom-espirit/cfc-spryker-docs/assets/67737044/6bcdccee-6f37-413b-b9d0-413d5a53abae)

* **Bridge** connects the CFC FirstSpirit module with the shop backend to allow fetching of product and category data to display it inside the ContentCreator
  * Implementation provided as Node.js based microservice
  * Needs to be hosted so that the FirstSpirit server can access it and it can access the Spryker Glue API
  * Can be obtained from [GitHub](https://github.com/e-Spirit/fcecom-bridge-api-spryker)
  * See [documentation](https://docs.e-spirit.com/ecom/fsconnect-com/FirstSpirit_Connect_for_Commerce_Documentation_EN.html#bridge)
* **CFC Frontend API Backend** connects the storefront with the CaaS to fetch the content managed by FirstSpirit via the CaaS
  * Node.js based microservice
  * Needs to be hosted so that it can be accessed by the editors browser and the Spryker server 
  * Can be obtained from [GitHub](https://github.com/e-Spirit/fcecom-frontend-api-backend)
  * See [documentation](https://docs.e-spirit.com/ecom/fsconnect-com-api/fsconnect-com-frontend-api/0.12.1/getting-started/#backend-server)
* **CFC Frontend API client** part is included in the storefront frontend and adds content editing functionalities when inside the ContentCreator
  * static.js file needs to be hosted so it can be accessed by the clients browser
  * Already fetched by the Spryker modules provided
  * Can be obtained via [npm](https://www.npmjs.com/package/fcecom-frontend-api-client?activeTab=readme), but static.js file will be provided
  * See [documentation](https://docs.e-spirit.com/ecom/fsconnect-com-api/fsconnect-com-frontend-api/0.12.1/getting-started/#static-pages)