The first step to work with Linked Ai API is signup in our platform http://linkedai.co/signup and fill the form, you will get a profile and a client token similar to this:

`7647d510-c1c4-11e8-ae19-efcf72e7c73f`

This token is the main key to access the API.

# Demo Data set

To create a project in Linked Ai you need to have a data set to work with, in this quick demo we are going to use a  [[pre uploaded data set|Demo data set]], if you want to use your own data set [[go here|Data set]] to learn how to upload your own.

Our demo data set contain 50 images of road signs like this ones:

![](https://github.com/dplinkedai/api/blob/master/img/20180906_182339.jpg)
![](https://github.com/dplinkedai/api/blob/master/img/20180907_095837.jpg)

`DatasetId: 19fdb340-bf3c-11e8-a687-2b6e95759375`

# Create Project

After you have your dataset id is time to create your own project using Linked Ai API.

`https://api.linkedai.co/v1/`

To create a project request you need to use this _`POST`_ request:

`projects/request`

body:

`{
    "name":"Road signs project",
    "instructions":"Tag all road signs in the image",
    "labelFormat":"XY",
    "exportType":"csv",
    "user":"7647d510-c1c4-11e8-ae19-efcf72e7c73f"
}`
