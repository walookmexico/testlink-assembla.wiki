# TestLink-Assembla Integration

## Setting up Assembla as an Issue Tracker in TestLink

The following steps will guide you to set up Assembla as an issue tracker in TestLink:

1-In the main page, and with an existing project, click on **Issue Tracker Management**.
![](http://69.46.5.164/imagenes_publicas/t01.png)
2-Click on **Create** to add a new issue tracker.
![](http://69.46.5.164/imagenes_publicas/t02.png)
3-A form will be displayed to add the issue tracker, add a name and select the type “assembla (interface:rest)”.
![](http://69.46.5.164/imagenes_publicas/t04.png)
4-In the field **Configuration** you'll need to write the user's **API key and API key secret** (these are found in the user profile in Assembla), and the **project name** (the space name in Assembla). To see the correct format to do so, follow these next steps:

4.1.Click on the link **Show configuration example** to see a configuration template.
![](http://69.46.5.164/imagenes_publicas/t05.png)
4.2.Copy the contents of the template and paste it in **Configuration**.

4.3.Within the tags **\<api_key>\</api_key>** and **\<api_key_secret>\</api_key_secret>**, write the matching keys.

4.4.Within the tags **\<space_id>\</space_id>** write the name of the project in Assembla. To finish, click Save.
![](http://69.46.5.164/imagenes_publicas/t06.png)

5-In the main page, click on **Test Project Management** to set up the project.
![](http://69.46.5.164/imagenes_publicas/t07.png)

6-Select a test project by clicking it's name.
![](http://69.46.5.164/imagenes_publicas/t08.png)

7-A form will be displayed with the project's data, in the section **Issue Tracker Integration**, check the option *Active* and select the issue tracker created in the previous steps and click *Save*.
![](http://69.46.5.164/imagenes_publicas/t09.png)

## Save a test execution creating an issue in Assembla

To save a test execution creating an issue in Assembla, follow the next steps:

1-In the main page click on **Execute Tests**.
![](http://69.46.5.164/imagenes_publicas/t10.png)

2-Select a test case and register the execution (writing the results of each step). After that, you'll see a form asking for the *Result* and *Execution duration* in minutes.
![](http://69.46.5.164/imagenes_publicas/t11.png)

3-Check the option for **Create Issue** and you'll see a form asking for the ticket's data. Follow the next steps:

* In the field *Issue Summary*, input the summary for the new ticket.
* In the field *Assigned to*, enter the user (in Assembla) to whom the ticket will be assigned to.
* In the field  *Estimate*, you may write the estimate time (in hours) for the duration of the ticket.
* In the field *Milestone*, select the milestone the ticket will belong to.
* In the field *Reported by*, select the user (in Assembla) who is reporting the ticket.
* In the option *File*, you may select a file (image, text file, etc) to attach to the new ticket.
* In the field *Issue Description* you can write a description of the issue reported.
![](http://69.46.5.164/imagenes_publicas/t12.png)

* Click on **Save execution** to save the results and generate the new ticket in Assembla with the specified data.

## Create a ticket in Assembla from a previously executed test case.

To create a ticket in Assembla after a test case has been executed and registered, follow the next steps:

1-Select a test case  and, in the column **BUG management** click the icon to create an Issue (see the picture) for the execution.
![](http://69.46.5.164/imagenes_publicas/t13.png)

2-A new window will appear showing the form to create a ticket in Assembla, fill the form with the data for the issue (as described in the previous section) and click *Save*.
![](http://69.46.5.164/imagenes_publicas/t14.png)

## Link an existing ticket in Assembla to a registered test case execution.



To link an existent ticket in Assembla after a test case has been executed and registered, follow the next steps:

1-Select a test case  and, in the column **BUG management** click the icon to link an existent Issue (see the picture) for the execution.
![](http://69.46.5.164/imagenes_publicas/t15.png)

2-A new window will display a form to link the ticket from Assembla, select the number of the ticket, you may write a comment, and click *Save*.
![](http://69.46.5.164/imagenes_publicas/t16.png)
