# Application Details

Application has following screens
* List Employees
*  Add Employees
*  View Employee Details
*  Custom Error Pages

Usage of Datastore: This application saves, retrieves and queries the data stored in the data store
Usage of Memcache: While viewing the employee details, application first checks the employee details in the memcache, if it finds it, it just used that information. However, if there's a miss, then it queries the data store to retrieve Employee details and then also saves it to Memcache and afterwards it renders the Employee details in the Template.

## Application: Employees CRUD application using Memcache and Datastore

## Environment: GO language with Google App Engine

## Author: Tahir Rauf