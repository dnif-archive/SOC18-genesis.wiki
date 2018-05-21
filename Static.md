## Process of feeding Dynamic data into DNIF A10 Container Using Postman Application
**About Postman :**  </br>

Postman is a application for interacting with HTTP APIs. It presents you with a friendly GUI for constructing requests and reading responses. </br>

<p align="center">
  <img width="200" height="200" src="https://user-images.githubusercontent.com/37012140/40294522-949dd5e0-5cf3-11e8-9da0-96ec3dff06e3.png">
</p>



**HTTP VERBS generally used in POSTMAN** </br>

**GET** : Read a specific resource (by an identifier) or a collection of resources.</br>

**HEAD** : Works same as GET, just returns the header.</br>

**PUT** : Update a specific resource (by an identifier) or a collection of resources. Can also be used to create a specific resource if the resource identifier is known before-hand.</br>

**DELETE** : Remove/delete a specific resource by an identifier.</br>

**POST** : Create a new resource. Also a catch-all verb for operations that don't fit into the other categories.</br>

## Steps carried out to feed data into DNIF Console using Postman Application: </br>

### Step 1 : Access the DNIF Container via SSH on a custom SSH Port i.e. 826 </br>

> a.	Login into the DNIF Container using the Host Machine and ssh using the root user to the mapped SSH Port using the following command.</br>

        `$ssh root@localhost -p 826`
</br>

<p align="center"> <a href="https://www.youtube.com/watch?v=DfUlRTr-hZM" target="_blank"><img src="http://img.youtube.com/vi/DfUlRTr-hZM/1.jpg" 
alt="Connect to SSH Video" width="480" height="360" border="10" align="center" /></a></p>

> b.	Enter the required password credentials as mentioned  in https://dnif.it/docs/guides/tutorials/access-dnif-container-via-ssh.html in order to access the DNIF Container. Following bash prompt should be visible in the terminal: </br>

![image](https://user-images.githubusercontent.com/37012140/40294631-091e8702-5cf4-11e8-8dd5-39cbf3c0242d.png)
</br>

> c.	Once logged into the terminal , check for the currently running services using the “supervisorctl” command as shown below: </br>

![image](https://user-images.githubusercontent.com/37012140/40294665-2ed0b7b8-5cf4-11e8-8cc2-ca5a4da79863.png)
 </br>
> d.	In order to Post request using Postman check for the following two services to be in RUNNING Mode.  </br>
> > 1.	httplistener : Running on Port Number : 9234 – Should be in RUNNING State  </br>
> > 2.	httpslistener: Running on Port Number : 9236—Should be in RUNNING State  </br>

> e.	In order to start the required services as shown in the screenshot below, use the following commands: </br>
supervisorctl >  start httplistener </br>
supervisorctl > start httpslistener </br>

![image](https://user-images.githubusercontent.com/37012140/40294732-70628eae-5cf4-11e8-95e2-0ca7e0d05531.png)
</br>

### Step 2: Download the Postman API Development Environment from the given link below: </br>

 https://www.getpostman.com/  </br>

![image](https://user-images.githubusercontent.com/37012140/40294797-a858bb30-5cf4-11e8-964a-385052b0f369.png)
 </br>

### Step 3: Once downloaded, open the Postman Desktop application:

> a.	Under Create New Tab, click on Create a Request in order to create a basic Request: </br>

![image](https://user-images.githubusercontent.com/37012140/40294839-d373cc92-5cf4-11e8-938d-485228b312c6.png)
</br>

> b.	Enter the following Details in Save Request Window: </br>
> > 1.	Request Name </br>

![image](https://user-images.githubusercontent.com/37012140/40294879-f8f791c4-5cf4-11e8-82fa-28023bf76ad6.png)
</br>

> > 2.	Request Description : Optional </br>
> > 3.	Select Collection : Postman-Echo </br>
> > 4.	Click on” Save to Postman Echo” button </br>
Save Request : </br>

![image](https://user-images.githubusercontent.com/37012140/40294982-54008fbc-5cf5-11e8-82ab-118545ab13ba.png)

</br>

### Step 4: Following Window is visible to the user: </br>
 
![image](https://user-images.githubusercontent.com/37012140/40295129-e0cd2ac2-5cf5-11e8-9184-8ddee7c5744e.png)

> a.	In order to POST JSON Data, Select POST option beside the mentioned URL Name: http://192.168.0.104:9234/json/receive </br>
![image](https://user-images.githubusercontent.com/37012140/40295134-e4ce0718-5cf5-11e8-9951-65545c8033b7.png)
 
> b.	Under Body Tab, Select on “raw” radio button and select JSON(application/json) as shown below: </br>
 
![image](https://user-images.githubusercontent.com/37012140/40295139-e86d9942-5cf5-11e8-8422-a419dae00d26.png)




> c.	After selecting JSON(application/json), following details should be visible under Header Tab. </br>
 
![image](https://user-images.githubusercontent.com/37012140/40295143-ece37c80-5cf5-11e8-8e30-ad9aeba75cb7.png)

> d.	Under the Body Tab , include the JSON data to be posted to the DNIF Console in the following format (key : value – dictionary format) : </br>
`[`
   `{“field1”: “data1”} ,`
   `{“field2:”data2”},`
`.`
`.`
`.`
 `{“field n”:”data n”}`
`]`
</br>
Refer the below screenshot to view the JSON data to be posted in the valid format. </br>
 
![image](https://user-images.githubusercontent.com/37012140/40295146-f1364358-5cf5-11e8-825b-5f78501e4c51.png)

> e.	Click on Send Button  </br>

The Request should be Posted and under Header Tab : Status of the Response should be “added” for the posted JSON data as shown below: </br>

 
![image](https://user-images.githubusercontent.com/37012140/40295150-f6264606-5cf5-11e8-8a00-aeeea9af5a65.png)



### Step 5: Login into DNIF Console using https://go.dnif.it/  </br>
   
![image](https://user-images.githubusercontent.com/37012140/40295156-facbc5e6-5cf5-11e8-9e61-9834cbf72c44.png)

> a.	DNIF Console should be visible as follows : </br>
 
![image](https://user-images.githubusercontent.com/37012140/40295161-fffb1f08-5cf5-11e8-8a76-56fd3ceabdac.png)

Posted Data should appear on the DNIF Console by using the following query under Search Tab : </br>
`_fetch * from event limit 100 ` </br>

![image](https://user-images.githubusercontent.com/37012140/40295166-04239f92-5cf6-11e8-8f51-95e4150020eb.png)


Entire Dataset: </br>


![image](https://user-images.githubusercontent.com/37012140/40295172-0897e4c0-5cf6-11e8-95b8-cd1e89208dd5.png)


