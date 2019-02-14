Welcome to the TEAM_AVID wiki!

Team Name Avid

### Team Members Names:
 

1. Atluri Venkata Akhila Krishna  -  Class Id:1

2. Kiran Rao                      -  Class Id:3

3. Ponduru Venkatesh              -  Class Id:29

4. Makkenna Sushmanth             -  Class Id:18

### LAB ID:9


***



                                      AUGMENTED REALITY IN EDUCATION

                                               E -SPOTTER

                       You want weapons? .....We’re  in library! .....
                                          Books! The best weapons in the world
### Introduction: 

The basic idea of augmented reality is overlaying virtual objects on a real world image thus "augmenting" the real world image which we currently see. This technology could be very useful in various domains like medicine, automobile, plane industry and space Research, Education.The aim of our project is to implement such system in educational processes.


### Project Goal And Objectives:

### Overall goal: 

The main goal of our project is to provide the details(price of the book,edition,author of the book,title of the book etc) of any book when we scan its ISBN number 

### Specific objectives: 

The main aim of our project is to give accurate information about the books who are passionate in reading them just by scanning ISBN number which is present on every single book and to furnish the details of author of the book,title of the book,edition of the book, price of book,interesting facts,related books etc. This can be done using augmented reality.For example,if  anyone who is travelling in a plane  who is reading a novel,and if we want to know the title and other details of the book without disturbing him/her then its very easy by using this application  because if we just scan the ISBN number of that book,the details will be in our hands and we can go through the e book at that instant of time.

### Specific features:

 The project focus on the outcome such as author, edition, price, summary of the book which is scanned by the user. Initially the book is kept in front the camera and the book is scanned by it. During the process of scanning, the alphabets on the book and ISBN code are converted into text format using vuforia(unity 3d). As the application is designed on the android platform, the text which is converted using vuforia is fed to the android application. The application sends and receives data of the book that is scanned from OCR(Optional Character Recognition) library. The text information is again fed to AWS book review api and information is received from the api which consists of price, edition, author and also costumer reviews of the book. Thus, the detailed information of the book is displayed on the screen of the application.

### Significance:

 Augmented reality in education will soon affect the conventional learning process. AR has the potential to change location and timing of studying, to introduce new and additional ways and methods.By using this application we can save a lot of time for searching a book and it is flexible to know the brief description of the book. Sometimes we don’t have any idea about the details of the book, then we can use this application very flexibly.The main significance is its very reliable and time saving.Some people spend too much time to know the details of the book by surfing various websites,so to avoid that we can go with this application. 

### Project plan:

### First iteration:

Stories(Issues):In this first Iteration we created 11 issues and completed all of them so we have closed them.Our issues are service description,usecase,userstories,class diagram , specific objectives,used api’s ,services,platforms,overall goal,project features.

Service Design: Previously we just had the  objective and main goal our project but during the first implement we have gained knowledge about the api’s to be used and on what platform does our project work and services to be used and we writing the usecase stories for the first increment.

Project Time lines :Our project proposal started at feb16,2018 and ended at feb23,2018.Our project consists of 4 members and each member contributed equally.

### Task responsibility:

Venkatesh:25%

sushmanth:25%

Akhila:25%   

Kiran:25%

![](https://github.com/kiranrao139/ASE_project/blob/master/Documentation/first%20increment%20bd.png)

![](https://github.com/kiranrao139/ASE_project/blob/master/Documentation/MILESTONES.png)

### First increment report:

### Existing services/ rest apis:

The project makes use of apis such as AWS book review, OCR library. Android platform is employed to implement the application. Json is used for data passing. Java and Mysql are used for the backend development of the project. As project is based on augmented reality it makes use of tools such as Vuforia, google vision, OCR conversion. In final stage C language is used to call the data.

### Rough idea of our project:

![](https://github.com/kiranrao139/ASE_project/blob/master/Documentation/Rough%20Idea.jpeg)

### Wireframes:

![](https://github.com/kiranrao139/ASE_project/blob/master/Documentation/wireframe1.png)

![](https://github.com/kiranrao139/ASE_project/blob/master/Documentation/wireframe2.png)

![](https://github.com/kiranrao139/ASE_project/blob/master/Documentation/wireframe3.png)

### Wireframes for login and register:

In this we need to give login details to login otherwise,if we have to signup

![](https://github.com/kiranrao139/ASE_project/blob/master/Documentation/login1.png)

![](https://github.com/kiranrao139/ASE_project/blob/master/Documentation/register1.png)

### Architectural Diagram:

![](https://github.com/kiranrao139/ASE_project/blob/master/Documentation/ase%20(1).png)

### Testing:

There is scope for two tests, one is the image whatever is scanned containing the alphabets should be converted into the text format and on the otherhand, test is done on the button whether it is redirecting to the appropriate url.

### Implementation:

Implementation involves the a flow of few steps. Front screen to scan the image and it is advisable to scan with ISBN code which consists of some numbers and alphabets. Java servlet code is developed for backened and is used for parsing the request, sending details to OCR api and the output will be the text present in the image. The book details are called from amazon api using simple c language.
 
### Service description:

Initially the book is kept in front the camera and the book is scanned by it. During the process of scanning, the alphabets on the book and ISBN code are converted into text format using vuforia(unity 3d). As the application is designed on the android platform, the text which is converted using vuforia is fed to the android application. The application sends and receives data of the book that is scanned from OCR(Optional Character Recognition) library. The text information is again fed to AWS book review api and information is received from the api which consists of price, edition, author and also costumer reviews of the book. Thus, the detailed information of the book is displayed on the screen of the application.

### Project Management:

Here we are describing our project management in terms of first increment.

Implementation status report:

Description:

We have done with Architectural part and created wireframes.Platform and environment setup was successfully done.In the platform and environmental setup we are using AndroidStudio,Vuforia environment and Amazon AWS account setup for bookdetails are being used.In the architectural part,we have drawn the architectural diagram representing the flow of process in our project that is scanning the ISBN number using VRcamera,later the information is sent to api’s and the the data is parsed from OCR library Api.

### Responsibility:

Akhila : Coding and documentation

Kiran : Documentation and usecase stories.

Venkatesh: Styling and wireframes,class diagrams.

Sushmanth: Architectural diagram,zenhub management

Time taken : For the first increment ,time taken is 50 hours totally(including all the members work)

### Contributions:

Akhila : 25%     

kiran:25%     

Venkatesh:25%   

sushmanth:25% 

### Work to be Completed:

Description: 

Further,we need to create frontend camera android layout,and also we need to setup vuforialibrary setup,Amazonapi setup.Atlast we need to dp architectural and wireframing.

### Responsibility:

Akhila: Vuforia library setup

Kiran: Architectural and wireframing

Venkatesh: Frontend camera setup

Sushmanth: Amazon api setup
 
Time to be taken: 250 hours

### Issues and Concerns:

1.Accuracy of image detection when scanning the book.

2.OCR image conversion accuracy might be bad at times.

3.Delay in getting response from Amazon can be present at times.

### Contribution chart:

![](https://github.com/team-9-avid/TEAM_AVID/blob/master/DOCUMENTATION/chart.png)

### Brief Description of our project:

SERVER:Apache tomcat

Browser based web application for frontend with HTML, CSS, JavaScript.
 
Backend: Java, MySql

Apis: AWS book review api, OCR library and apis. 

Data passing: JSON. 

Editor: Eclipse. 


### Implementations:

1. Scan the book & author page 

2. API to Upload to OCR conversion server to convert image to text 

3. Receive text from api and parse the data 

4. Call amazon apis from parsed data 

5. Page to display amazon api data 


### Overall flow: 

1. Scan page .jsp 
a.	Scan Image , Submit
i.	Better to scan with ISBN number. 
ii.	Java Servlet Code 
1.	Parse the request 
2.	Send Details to OCR api - Either on server or third party api. 
3.	Output would be Text present in the image. 
Show output to user.     
b.	Show book details 
c.	Servlet to take the user request 
1.	Call the amazon book review api.     
          Eg: C language 
2. Output results page. .jsp


### Bibliography:

https://www.youtube.com/watch?v=xABltd3_Zio

https://developer.android.com/reference/packages.html

https://docs.aws.amazon.com/AWSECommerceService/latest/DG/EX_LookupbyISBN.html

https://library.vuforia.com/api


### Contribution: 
akhila: 25%   

kiran:25%   

venkatesh:25%   

sushmanth:25%



