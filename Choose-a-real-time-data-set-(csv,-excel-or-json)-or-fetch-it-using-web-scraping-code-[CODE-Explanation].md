We used simple Python-based code to parse the data out of the data source. This helped us to use Python-based libraries like Beautiful Soup ver 4.0 in our code. Using the same we were also free to store the data in the required format i.e., the xls/json/csv formats to store the data and further post the data to the platform used (DNIF). 

Python Commands:
Libraries Used-
> 1.	Schedule
> 2.	Time
> 3.	BeautifulSoup4 (bs4)
> 4.	Request
> 5.	Urlopen
> 6.	Csv
> 7.	Json


![image](https://user-images.githubusercontent.com/37012140/40293406-6e686e12-5cee-11e8-91b3-9146c9aad6f5.png)

Process: -
>1)	Web scrapping
>> a)	BeautifulSoup4
>2)	Add to text
>> a)	Request
>3)	Delete Duplicate
>>a)	CSV
>4)	Convert CSV to Json
>>a)	CSV
>>b)	JSON
>5)	Enable Scheduler
>>a)	Schedule


<p align="center">
  <img width="500" height="500" src="https://user-images.githubusercontent.com/37012140/40293412-78ec4502-5cee-11e8-9a66-b2164690f4de.png">
</p>






Description: -
●	In python it will be recommended to import libraries in first phase of the code. </br>

![image](https://user-images.githubusercontent.com/37012140/40293417-7f3a648e-5cee-11e8-93c1-a37cc85c7244.png)

 
●	Next, we initialize a file called Bruteforce.txt and provide it with the headers. </br>

![image](https://user-images.githubusercontent.com/37012140/40293428-8493cc72-5cee-11e8-89fb-913045310132.png)
 

●	Now web scrapping of bruteforcers.net begins and append in the list column by column according to the headers provided initially. </br>

![image](https://user-images.githubusercontent.com/37012140/40293432-8e35c0f0-5cee-11e8-9b2a-a09e6e1c3abb.png)
 
●	Now we match currently scrapped data with previously scrapped stored data so that we can update the content dynamically without repetition and store it in a csv.  </br>

![image](https://user-images.githubusercontent.com/37012140/40293438-9428d43e-5cee-11e8-96b2-688bb0b24feb.png) 
 
●	Now we convert the csv stored in a previous step to json as DNIF platform requires json file. </br>

![image](https://user-images.githubusercontent.com/37012140/40293447-a0ed75bc-5cee-11e8-9beb-d580ebb2ecd7.png)
 
●	Now we initialize the scheduler so that we get updated data every 5 seconds and delete and update csv every 11 seconds. </br>

![image](https://user-images.githubusercontent.com/37012140/40293455-a916879c-5cee-11e8-8295-171a66358da8.png)
 

●	Repeat above code until python is interrupted </br>

![image](https://user-images.githubusercontent.com/37012140/40293460-ae55a6f2-5cee-11e8-9342-bdb5e3374247.png)
 

