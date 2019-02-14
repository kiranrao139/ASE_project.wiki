
## AUGMENTED REALITY IN EDUCATION

## Increment 2

***

### Team Name : Avid

Github link : https://github.com/kiranrao139/ASE_project

Lab Id : 9

Team Members :

1. Atluri Venkata Akhila Krishna      -   Class Id : 1

2. Kiran Rao Boinapally               -   Class Id : 3

3. Ponduru Venkatesh                  -   Class Id : 29

4. Makkenna Sushmanth                 -  Class Id : 18

### Existing Services/REST API:

The project makes use of apis such as AWS book review, OCR library. Android platform is employed to implement the application. Json is used for data passing. Java and Mysql are used for the backend development of the project. As project is based on augmented reality it makes use of tools such as Vuforia, google vision, OCR conversion. In final stage C language is used to call the data.

### Detail Design of Features (using tools) :

### Wireframes and mockups :

### Login page

![](https://github.com/kiranrao139/ASE_project/blob/master/Documentation/login1.png)

### Register Page

![](https://github.com/kiranrao139/ASE_project/blob/master/Documentation/register1.png) 

### Camera

 ![](https://github.com/kiranrao139/ASE_project/blob/master/Documentation/wireframe2.png)

### Book Info

![](https://github.com/kiranrao139/ASE_project/blob/master/Documentation/wireframe3.png) 


### Design in unity:

Vuforia license key is generated.

![](https://github.com/kiranrao139/ASE_project/blob/master/Documentation/increament%202/vuforialicense%20key.png)

The following screenshot shows that the image target data base is created in the vuforia.

![](https://github.com/kiranrao139/ASE_project/blob/master/Documentation/increament%202/imageDataTarget.png)

A picture of the book is uploaded in the image target database. It depicts the main points for cover page reading and also gives rating for the image quality.

![](https://github.com/kiranrao139/ASE_project/blob/master/Documentation/increament%202/story.png)

A simple text “hello world” is designed in the unity software.

![](https://github.com/kiranrao139/ASE_project/blob/master/Documentation/increament%202/designInUnity.png)



### Output 1

![](https://github.com/kiranrao139/ASE_project/blob/master/Documentation/increament%202/Screenshot_2018-03-13-20-22-47-087_com.PMD.BookReview.png) 


### Architecture diagram

![](https://github.com/kiranrao139/ASE_project/blob/master/Documentation/ase%20(1).png)

 

### User stories : 

As a user, I should be able to signIn/signUp in to the smart education app successfully so that I can search for any book and its basic information.

### Acceptance Criteria :

•	User should be able to see the below mentioned fields once the application is opened. 

o	Application name title (education)
o	User Name Text Field
o	Password Text Field
o	Sign In Button
o	Registration Link “for account creation.”

•	Registered user should be able to enter username and password for successful login into the application.

•	An error message “please enter valid User Name and password” should get displayed  when user tries to enter invalid/ no value in the user name and password text fields.

•	User should get below mentioned fields once the register button is clicked.

o	Registration Form title
o	First name Text Field
o	Last name Text Field
o	Email address Text Field
o	Password Field
o	Confirm password Text field
o	Submit Button
o	Reset Button
 




### Testing:

Unit testing:

![](https://github.com/kiranrao139/ASE_project/blob/master/Documentation/increament%202/UnitTestCases.PNG)



 

### Implementation:

Implementation involves a flow of few steps. Front screen to scan the image and it is advisable to scan the cover page. Java servlet code is developed for backend and is used for parsing the request, sending details to OCR api and the output will be the text present in the image. The book details are called from amazon api using simple c language. 
Deployment: 

The application is deployed in the android and we the output is shown below.

![](https://github.com/kiranrao139/ASE_project/blob/master/Documentation/increament%202/Screenshot_2018-03-13-20-22-47-087_com.PMD.BookReview.png) 
 
![](https://github.com/kiranrao139/ASE_project/blob/master/Documentation/increament%202/Screenshot_2018-03-19-22-38-52-979_com.PMD.BookReview.png)

### Project Management:

Implementation Status Report:

Description:

Frontend camera android layout is created as well as vuforia library setup, Amazon api setup is also done. The android app is created using the vuforia, unity open source software. The app is designed so as to facilliate the camera to scan objects, particularly 	book in real world. Initially when the application is made to open, it will be redirected to the camera screen directly so as to scan the real world books. As soon as the book is scanned the objects or the animals whatever on the coverpage of the book is displayed in 3d animation and also the 3d text is displayed which contains the deatils of the book such as edition, author.

### Responsibility:

Akhila : Vuforia library setup and created image database

Kiran : imported vuforia license key and image target database inside unity  & building the app on the android phones.

Venkatesh : Frontend camera setup and imported android sdk inside unity

Sushmanth :  amazon api setup, projected 3D model on the top of image target

Time taken: 250 hours

Contribution chart:
 
![](https://github.com/kiranrao139/ASE_project/blob/master/Documentation/increament%202/contribution%20chart2.PNG)

Contribution: akhila: 25% kiran:25% venkatesh:25% sushmanth:25%









### Increment 2 Burndown Chart :

![](https://github.com/kiranrao139/ASE_project/blob/master/Documentation/increament%202/increment%202%20burndown%20chart.png)

 
### Work to be completed:

Calling details of the book from the Amazon api and searching for the best selling books from the social networking sites

### Responsibilities :

Akhila : code for converting the normal text to animated text

Kiran : search for the best selling book in social networking sites.

Venkatesh :  need to search the book info through amazon api

Sushmanth : need to mashup the social network analysis and amazon api  results

Time to be taken : 250 hours

### Bibliography :

https://www.youtube.com/watch?v=xABltd3_Zio

https://developer.android.com/reference/packages.html

https://docs.aws.amazon.com/AWSECommerceService/latest/DG/EX_LookupbyISBN.html

