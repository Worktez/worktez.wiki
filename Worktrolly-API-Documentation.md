# INTRODUCTION
Application Programming Interface(API) is a set of functions that allow for creation of applications that access data and other features of other applications, services or operating systems.
##### Where to find APIs in our code?<br>
Go to the code
* functions
* model <br>
and you will find the list of APIs.



### Lib.js (available in every API)
The lib.js file is the only place within the API where the db is accessed. This db is exported from the lib.js within the application folder.


APPLICATION 
Application API is used for the basic data of the app.The data in here is used a total of are created and completed by different users and teams. 
The Application API resides in the following structure:
It contains of only one file:
Lib.js
The following functions are present within the lib.js-

setApplication() collects information and stores in the given properties which are then stored in firebase. It then returns a promise.
updateApplication() function works similar to setApplication() except only the fields which need to be updated are passed as parameters in the form of a JSON object.
getApplication() function is called to obtain the data of teh app .                   If the doc exists, the doc data is returned in the form of a promise.
Lastly, the createSprintName() function creates a sprint name by taking sprintId as a parameter.
If sprintId is -1 then it returns “Backlog”
If sprintId is -2 then it returns “Deleted”
Else it returns the sprint number.

ACTIVITY 
The activity API is used for various functions such as addActivity, getActivity, etc.
The Activity API reside in the following structure:

It consists of the following files:
addActivity.js

addActivity.js file basically deals with the organization's activity collection in the database and helps in tracking the actions taken on every task. 
The addActivity()  function has various arguments.
A new promise is created to store getActivities, if activityDoc is not undefined then the activity gets updated in updateActivities(),else set new activity using setActivities().
Then the promise is returned with a message or an error depending on the case.
A new function createActivityId with argument actionId returns the latest activityId.

  lib.js
There are four functions in this file:

setActivities() is called with all the fields present in the firestore database.Here, the fields are set to the values that are passed as parameters and a promise is returned.
updateActivities() works similar to setActivities. The only difference is that here, the fields which need to be updated are passed as parameters in the form of a JSON object.
getActivities() requires the orgDomain , taskId as the parameters and returns the activity details corresponding to that particular parameter , if it exists. It then returns a promise.
setAction() is called with all the fields present in the firestore database.Here, the fields are set to the values that are passed as parameters and a promise is returned.




EMAIL
When a new member is to be added to a team, email API generates an email that will be sent to the person as an invite to join the team.

The email API resides in the following structure:


It contains of only one file:
lib.js


lib.js
There is only one function in this file.

sendMail() function accepts arguments related to information which is required to generate an invitation email.A promise is returned at the end.

ORGANIZATION
The Organization API is used for creating and updating Organizations and also to get and update applications.

The Organization API resides under the following structure:


organization.js :
The organization.js file is the starting point for all API calls related to organisations. Every call to the API is forwarded to the organization.js file. The required functions are imported using the require function.
The functions.https is used to create a function that handles HTTP events. The event handler for an HTTP function listens for the onRequest() event.
The onRequest() event has two arguments -
Request object gives you access to the properties of the HTTP request sent by the client.
Response object gives you a way to send a response back to the client.
The mode is fetched from the body of the data brought by the request and checked if the mode is ‘create’ .
To create the createOrg(request, response) is called.


createOrg.js
In this an organization is auto setup using firebase tools and  fetch application data and update applications.
setOrg , getOrg - functions present in lib.js.
getOrgRawData - fetch the organization data.
setOrgRawData - auto setup organization data.
All the details passed in through the body of the request are stored in variables for easy access.
In the first promise The organization is obtained using the createOrg function and then the getOrg(orgDomain) is called to check if the organization is undefined or not.
If the organization is undefined the setOrg() function is called with all the required details as parameters. Then the firestore resolves the first promise.
In second promise, similarly it checks if AppDeatails document exist in raw data collection of Organization Domain document
If not it creates a new one and also updates(increments) the TotalNumberOfOrganization in Appdetails of Raw Collection which is not under OrganizationDomain Document.Then Firestore resolves the second promise.API resolves all promises and returns to UI. 
If the organization is created successfully return "Created Organization Successfully" else return "Error Creating Organization" 

lib.js:      
There are seven functions present in lib.js.

setOrg() function is called with all the fields present in the firestore database. To get to the particular Organization, move through: Organizations > orgDomain.
updateOrg() function works similar to setOrg except only the fields which need to be updated are passed as parameters in the form of a JSON object.
The getOrg() function is called to obtain the data of a particular doc by passing in the orgDomain as a parameter. 
getOrgUseAppKey() function is called to fetch the data from the doc for the organization.
setOrgRawData() function is called with all the fields present in firebase tools to get the particular organization -Organizations > orgDomain > RawData > AppDetails.
updateOrgRawData() function works on which fields need to be updated in the form of a JSON object.
getOrgRawData() function is called to get data of a particular organization.

7. TASKS
The task API is used for creating new tasks , updating tasks , log work and deleting tasks .

The task API recides under the following structure:



1. Tasks.js :
The tasks.js file is the entry point for all task related API calls. Every API call made is redirected to the tasks.js file. First the required functions are imported using the require function which is the easiest way to include modules that exist in separate files.
The functions.https is used to create a function that handles HTTP events. The event handler for an HTTP function listens for the onRequest() event.
The onRequest() event has two arguments - request and response
Request object gives you access to the properties of the HTTP request sent by the client
Response object gives you a way to send a response back to the client.
The cors support is also enabled using the cors code block.
The mode is fetched from the body of the data brought by the request and checked if the mode is ‘create’ , ‘edit’, ‘delete’ or ‘update log work’. 
If the mode is ‘create’ the createNewTask(request, response) is called.
If it is ‘edit’ the editTask(request, response) is called. 
If it is ‘delete’ the deleteTask(request, response) is called.
If it is ‘log’ the logWork(request, response) is called.


2. createTask.js :
This is used to create a new task. The various functions required for creating a new task are imported using the require function:
createSprintName: assigning the sprint in which tasks need to be completed.
addActivity:  create task and gives details of task
getOrgUseAppKey:-use to get orgDetails and organization id.
getOrgRawData,updateOrgRawData:for obtaining organization’s data by passing orgDomain and for updating organization’s data .
getSprint , updateSprint , setSprint : update the sprint if more tasks are added.
updateTeamDetails , getTeam : assigning team to complete task.
setTask : function present in lib.js.

All the details passed in through the body of the request are stored in variables for easy access.
In the first promise made , we assign a team to perform the task using getTeam , updateTeamDetails. Once the team is assigned then we call the function setTask and addActivity which will provide all the details for creating tasks.
Then the second promise is made , we have to assign the sprint in which tasks need to be completed. This  will be done by using getSprint and updateSprint. If the sprint is undefined the setSprint function  is called with all the required details as parameters to create a new sprint.
When API resolves all the promises and returns to UI and the task is created then return “ Task created successfully”  else return “ error creating task” .


3. deleteTask.js :

The deleteTask.js is used to delete a particular task which was already created.The API receives all the data from task data sent by the user and it also computes new data which are required.In deleteTaskPromise promise, API tries to get the document AppKey=appKey from Organization. 
Using getOrgUseAppKey. For each document it gets an Organization Domain.
First in the 1st promise, it will get the taskId document from the Task collection of Organization Domain Document.Then the API will update SprintNumber to -2 to tell the application it is a deleted task.
Then in the 2nd promise, we will get the sprintId document from Sprints Collection of Organization Domain Document.Then We get the totalNumberOfTask, totalCompletedTask and totalUncompletedTask.  If task status is completed then compute new values of totalCompletedTask and totalUncompletedTask.
Then Update the above variables in the firestore.Call addActivity API. Resolve all promises and Return to UI. 
If the task got deleted return “ deleted task successfully “ else return “ error deleting task “ .

4. editTask.js :
editTask.js is used to edit the task.The API receives all the data from task data sent by the user and it also computes new data which are required.
In editTaskPromise promise, get all the documents with AppKey = appKey in the Organizations collection. Using getOrgUseAppKey. For each item get the Organization Domain.
If editedSprintNumber is not equal to previousId then in the first promise, get the task data from previousSprintId document of Sprints collection in Organization Domain document.After this, compute the new values of task data and Update the task data in firstore.
Then in the 2nd promise, get the editedSprintId document from Sprints collection of documentId document.If Document Exists ,get the task data and compute the new values and then Update the new task data in Firstore in a promise.
Else initialize all the task data and make the new changes in it and then create a new document with editedsprintId name in Sprints collection .
In the 3rd promise, get the taskId document from the tasks collection of the Organization Domain  document.
Then Update all the new task data in it and store it in firestore.Call addActivity API .Then Resolve all promises and return to UI. 
If the task is updated successfully return “ edited task successfully “ else return “ error editing task “ 

5. logwork.js :
 logwork.js  is used to store the log data for tasks and store it in a firestore.
In logTaskPromise promise, get all the documents with AppKey=appKey and get the organization domain from the document.Then in the first promise, get the document with taskId document in Tasks collection of Organization Domain document.
Get the logWorkTotalTime and compute the new value of it.Then If status is completed, compute completion date.Then Update this data in the same document in the firestore.
Then in the second promise, get the document with the AppDeatils document in the RawData collection of Organization Domain documents. Using getOrgUseAppKey. 
Get the totalCompletedTask and totalUncompletedTask.Then If status is completed compute new values of the above variables.Then Update this data in the same document in the firestore.
Then in the second promise, get a document with fullSprintId document in Sprints collection of Organization Domain document.
Get the totalCompletedTask and totalUncompletedTask.Then If status is completed compute new values of the above variables.
Then Update this data in the same document in the firestore.Call addActivity APIResolve all the promises and return to UI.
If the work is logged return “ logged work successfully “ else return “ error logging work“ 

 6. lib.js :
setTask is called with all the fields present in the firestore database. To get to the particular task, move through:
-> Organizations -> orgDomain ->Tasks-> taskId 
Here, the fields are set to the values passed as parameters and a promise is returned.
updateTask works similar to setTask except only the fields which need to be updated are passed as parameters in the form of a JSON object.
getTask requires the orgDomain and taskId as the parameters and returns the task details corresponding to that particular taskId, if it exists.

7. TASKS
The task API is used for creating new tasks , updating tasks , log work and deleting tasks .

The task API recides under the following structure:



1. Tasks.js :
The tasks.js file is the entry point for all task related API calls. Every API call made is redirected to the tasks.js file. First the required functions are imported using the require function which is the easiest way to include modules that exist in separate files.
The functions.https is used to create a function that handles HTTP events. The event handler for an HTTP function listens for the onRequest() event.
The onRequest() event has two arguments - request and response
Request object gives you access to the properties of the HTTP request sent by the client
Response object gives you a way to send a response back to the client.
The cors support is also enabled using the cors code block.
The mode is fetched from the body of the data brought by the request and checked if the mode is ‘create’ , ‘edit’, ‘delete’ or ‘update log work’. 
If the mode is ‘create’ the createNewTask(request, response) is called.
If it is ‘edit’ the editTask(request, response) is called. 
If it is ‘delete’ the deleteTask(request, response) is called.
If it is ‘log’ the logWork(request, response) is called.


2. createTask.js :
This is used to create a new task. The various functions required for creating a new task are imported using the require function:
createSprintName: assigning the sprint in which tasks need to be completed.
addActivity:  create task and gives details of task
getOrgUseAppKey:-use to get orgDetails and organization id.
getOrgRawData,updateOrgRawData:for obtaining organization’s data by passing orgDomain and for updating organization’s data .
getSprint , updateSprint , setSprint : update the sprint if more tasks are added.
updateTeamDetails , getTeam : assigning team to complete task.
setTask : function present in lib.js.

All the details passed in through the body of the request are stored in variables for easy access.
In the first promise made , we assign a team to perform the task using getTeam , updateTeamDetails. Once the team is assigned then we call the function setTask and addActivity which will provide all the details for creating tasks.
Then the second promise is made , we have to assign the sprint in which tasks need to be completed. This  will be done by using getSprint and updateSprint. If the sprint is undefined the setSprint function  is called with all the required details as parameters to create a new sprint.
When API resolves all the promises and returns to UI and the task is created then return “ Task created successfully”  else return “ error creating task” .


3. deleteTask.js :

The deleteTask.js is used to delete a particular task which was already created.The API receives all the data from task data sent by the user and it also computes new data which are required.In deleteTaskPromise promise, API tries to get the document AppKey=appKey from Organization. 
Using getOrgUseAppKey. For each document it gets an Organization Domain.
First in the 1st promise, it will get the taskId document from the Task collection of Organization Domain Document.Then the API will update SprintNumber to -2 to tell the application it is a deleted task.
Then in the 2nd promise, we will get the sprintId document from Sprints Collection of Organization Domain Document.Then We get the totalNumberOfTask, totalCompletedTask and totalUncompletedTask.  If task status is completed then compute new values of totalCompletedTask and totalUncompletedTask.
Then Update the above variables in the firestore.Call addActivity API. Resolve all promises and Return to UI. 
If the task got deleted return “ deleted task successfully “ else return “ error deleting task “ .

4. editTask.js :
editTask.js is used to edit the task.The API receives all the data from task data sent by the user and it also computes new data which are required.
In editTaskPromise promise, get all the documents with AppKey = appKey in the Organizations collection. Using getOrgUseAppKey. For each item get the Organization Domain.
If editedSprintNumber is not equal to previousId then in the first promise, get the task data from previousSprintId document of Sprints collection in Organization Domain document.After this, compute the new values of task data and Update the task data in firstore.
Then in the 2nd promise, get the editedSprintId document from Sprints collection of documentId document.If Document Exists ,get the task data and compute the new values and then Update the new task data in Firstore in a promise.
Else initialize all the task data and make the new changes in it and then create a new document with editedsprintId name in Sprints collection .
In the 3rd promise, get the taskId document from the tasks collection of the Organization Domain  document.
Then Update all the new task data in it and store it in firestore.Call addActivity API .Then Resolve all promises and return to UI. 
If the task is updated successfully return “ edited task successfully “ else return “ error editing task “ 

5. logwork.js :
 logwork.js  is used to store the log data for tasks and store it in a firestore.
In logTaskPromise promise, get all the documents with AppKey=appKey and get the organization domain from the document.Then in the first promise, get the document with taskId document in Tasks collection of Organization Domain document.
Get the logWorkTotalTime and compute the new value of it.Then If status is completed, compute completion date.Then Update this data in the same document in the firestore.
Then in the second promise, get the document with the AppDeatils document in the RawData collection of Organization Domain documents. Using getOrgUseAppKey. 
Get the totalCompletedTask and totalUncompletedTask.Then If status is completed compute new values of the above variables.Then Update this data in the same document in the firestore.
Then in the second promise, get a document with fullSprintId document in Sprints collection of Organization Domain document.
Get the totalCompletedTask and totalUncompletedTask.Then If status is completed compute new values of the above variables.
Then Update this data in the same document in the firestore.Call addActivity APIResolve all the promises and return to UI.
If the work is logged return “ logged work successfully “ else return “ error logging work“ 

 6. lib.js :
setTask is called with all the fields present in the firestore database. To get to the particular task, move through:
-> Organizations -> orgDomain ->Tasks-> taskId 
Here, the fields are set to the values passed as parameters and a promise is returned.
updateTask works similar to setTask except only the fields which need to be updated are passed as parameters in the form of a JSON object.
getTask requires the orgDomain and taskId as the parameters and returns the task details corresponding to that particular taskId, if it exists.

8. Patches
The patch API is used for updating the products as the updates are given in the form of patches.
The patch API reside under following structure :-


1.  patch.js :
The patch.js file is the entry point for all patch related API calls. Every API call made is redirected to the patch.js file. First the required functions are imported using the require function which is the easiest way to include modules that exist in separate files.
The functions.https is used to create a function that handles HTTP events. The event handler for an HTTP function listens for the onRequest() event.
The onRequest() event has two arguments - request and response
Request object gives you access to the properties of the HTTP request sent by the client
Response object gives you a way to send a response back to the client.
The cors support is also enabled using the cors code block.
The mode is fetched from the body of the data brought by the request and checked if the mode is ‘patch1’ , ‘patch2’, ‘patch3’ , ‘patch4’  or ‘patchModerator’. 
If the mode is ‘patch1’ the patch1(request, response) is called.
If it is ‘patch2’ the patch2(request, response) is called. 
If it is ‘patch3’ the patch3(request, response) is called.
If it is ‘patch4’ the patch4(request, response) is called.
If it is ‘parchModerator’ the patchModerator(request, response)is called.
    
2. patchModerator.js :
patchModerator.js file is used to create a patch document by using getPatchData , setPatch both the functions present in lib. 
Then in the first promise we fetch a patch document by using getPatchData.
 If the patch is undefined then the setPatch function is called with all the fields present in the firestore database.
 After the promise resolve if the document is created then return “patch document created successfully “ or else “ error in creating patch document”

3. setPatch.js :
setPatch.js file is used to create other patches.  By using getPatchData , setPatch both the functions present in lib. 
We fetch data from patch1 using getPatchData if the patch is undefined , setPatch function is called to create patch1 which fixes all the counters of the team.  
Now  We fetch data from patch2 using getPatchData if the patch is undefined , setPatch function is called to create patch2 which adds a new field to all the tasks with default value.
Now We fetch data from patch3 using getPatchData if the patch is undefined , setPatch function is called to create patch3 which allows the user to change a particular field in relevant tasks, enter field name and field value to get the task details.

4. lib.js :
 The lib.js file is the only place within the API where the db is accessed. This db is exported from the lib.js within the application folder.

setPatch() function is called with all the fields present in the firestore database and to create a patch. 
updatePatchData() works similar to setTask() except only the fields which need to be updated are passed as parameters in the form of a JSON object.
getPatchData() function is called to check if the patch exists or not.

5. patch1.js :
Patch1.js  file is used to fix counters of all the sprints and teams . 
First the firebase-firestore is set up using admin access. Then in the first promise we will fetch orgDomain and teamId data to get to the teamDoc using getTeamUseTeamId and log “executing promise 1 of patch 1.” If the total sprint is 0, call createSprintId .  Now create Backlog and Deleted with Default Values if they don't exist by using createBacklogAndDeleted. Now call sprintCounters.
Then in promise 2 we have to assign task to team through ,
Organization -> orgDomain -> tasks -> teamId -> team
Then log “executing promise 2 of patch 1”
Then call updateTeamDetails to update the JSON file here.
If both promises are resolved then return “patch1 executed successfully”. And do updatePatchData to log “counters updated” or else log “error occurred in updating counters”.
Now call function sprintCounters , if it shows the added sprint then show status “completed” or else updateSprint to resolve the promise.
Now call function createSprintId , if it shows sprint no. -1 then return “Backlog” and if sprint no. is -2 then return “deleted” 
Now call createBackLogAndDeleted if the doc does not exist then do setSprint and resolve the promise.

6. patch2.js:
patch2.js file is used to add a new field to all the tasks with a default value. In first promise we have to get to the task through 
Organization -> orgDomain -> Tasks -> task. And log executing promise 1 of patch2. And call update tasks .
After the promise is resolved, show “OK , patch2 is executed”.
And call updatePatchData to get orgDomain and uid.
If everything goes well log “counters updated” or else log “patch error in updating counters”.

7. patch3.js:
patch3.js file is used to allow the user to change a particular field in relevant tasks, enter field name and field value to get the task details. In first promise we have to get to the field value through 
Organization -> orgDomain -> Tasks -> oldFieldValue -> task. And log executing promise 1 of patch3. And call updateTask .
After the promise is resolved, show “OK , patch3 is executed”.
And call updatePatchData to get orgDomain and uid.
If everything goes well log “updated” or else log “patch error in updating value”.


8. patch4.js:
patch4.js file is used to update the uid of previous activities. In promise 1 we get to the activities through Organization> orgDomain > Activity > activities.
 call updateActivities to get to the actions through Organization >orgDomain > Activity > activityId > Action > actions .
 And log “activity length is” if the length is greater than 0 then log “Action” “for Activity” . Then call updateAction to get uid .
After the promise is resolved successfully , show “ok , patch4 executed” and “activities updated” else show “patch error in updating activities.”





