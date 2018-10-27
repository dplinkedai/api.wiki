The first step to work with Linked Ai API is signing up in our platform http://linkedai.co/signup and fill the form, you will get a profile and a client token similar to this:

`7647d510-c1c4-11e8-ae19-efcf72e7c73f`

This token is the main key to access the API.

# Demo Data set

To create a project in Linked Ai you need to have a data set to work with, in this quick demo we are going to use a  [[pre uploaded data set|Demo data set]], if you want to use your own data set [[go here|Data set]] to learn how to upload your own.

Our demo data set contains 50 images of road signs like this ones:

![](https://github.com/dplinkedai/api/blob/master/img/20180906_182339.jpg)
![](https://github.com/dplinkedai/api/blob/master/img/20180907_095837.jpg)

`DatasetId: 19fdb340-bf3c-11e8-a687-2b6e95759375`

# Linked Ai API

`https://api.linkedai.co/v1/`

# Create Project request

After you have your data set id is time to create your own project using Linked Ai API.

To create a project request you need to use this _`POST`_ request:

`projects/request`

body:

`{
    "name":"Road signs project",
    "instructions":"Tag all road signs in the image including the poles",
    "labelFormat":"XY",
    "exportType":"csv",
    "user":"7647d510-c1c4-11e8-ae19-efcf72e7c73f"
}`

The _name_ is the main identifier of your project, the _instructions_ are one of the most important components of the project, this is where you explain the kind of work you need to be done, the _labelFormat_ is the coordinates format which are exported in X-Y coordinates or Well-Known Text (WKT strings), the _exportType_ is the format you want to receive the the data back to you, and the _user_ is the token you received before.

You will get a response similar to this one:

`{
    "userId": "7647d510-c1c4-11e8-ae19-efcf72e7c73f",
    "projectId": "55b2aaa0-d817-11e8-9a7b-81b17fa1dcbe",
    "name": "Road signs project",
    "instructions": "Tag all road signs in the image including the poles",
    "labelFormat": "XY",
    "exportType": "csv",
    "createdAt": 1540445536843,
    "lastModify": 1540445536843
}`

# Get project requests

If you want to see all the projects you have created you can use this _`GET`_ request:

`projects/request/{userId}/list/`

You will get a response similar to this one:

`[ {
    "userId": "7647d510-c1c4-11e8-ae19-efcf72e7c73f",
    "projectId": "55b2aaa0-d817-11e8-9a7b-81b17fa1dcbe",
    "name": "Road signs project",
    "instructions": "Tag all road signs in the image including the poles",
    "labelFormat": "XY",
    "exportType": "csv",
    "createdAt": 1540445536843,
    "lastModify": 1540445536843
} ]`

# Configure project request

After creating your project request you need to configure it with the classes you want to have labeled in the data set. Here is an example of a json with the classes to tag in this demo, if you want to learn more about how to create your classes json see the doc.

`[{
    "name":"road_sign",
    "color":"orange"
}]`

To configure your project request use this _`PUT`_

`projects/request/{projectId}`

And the request should look like this:

`{
    "user": "7647d510-c1c4-11e8-ae19-efcf72e7c73f",
    "datasetId":"19fdb340-bf3c-11e8-a687-2b6e95759375",
    "labelType":"2dbox",
    "classes":[{
        "name":"road_sign",
        "color":"orange"
    }]
}`

The _user_ is the token you received before, the _datasetId_ is the one you get from the demo data set or after creating your own data set, the _labelType_ is the the kind of labeling you want: 2dbox, segmentation, polygon, line, etc. The _classes_ are the ones you need in your model.

The response will look like:

`{
    "status": true,
}`

# Execute your project

When your project request is configured, you are ready to send the project to be executed by our human force that will tag the data for you, following your instructions, for this you need to use this _`POST`_ request:

`projects/`

With this body:

`{
	"user": "7647d510-c1c4-11e8-ae19-efcf72e7c73f",
	"projectId": "e8894430-c212-11e8-80ad-3f87bcd9f36a"
}`

You need to send your _user_ token and the _projectId_ if everything is correct we will receive your request and here's where the magic starts, you will be notified via email when your project is done.(Working with demo data sets is free)

The project response is:

`{
    "status": "pending",
    "createdAt": 1540449684936
}`

The initial state of your project is _pending_ and it will be review by one of our QA managers who will verify the data and if everything is correct accept the project and the labelers will start working.

# Data tagged

When we receive your data our taggers work like this with it and you get back a JSON to put in your model training.

![](https://github.com/dplinkedai/api/blob/master/img/Screen%20Shot%202018-10-26%20at%207.49.30%20PM.png)
![](https://github.com/dplinkedai/api/blob/master/img/Screen%20Shot%202018-10-26%20at%207.50.01%20PM.png)


