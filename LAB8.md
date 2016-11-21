# LAB ASSIGNMENT 8

## Question 1
Implement a web server proxy (related to your own project) to integrate data from at least two Rest services.

## Answer:
* Created **TWO** services on the server side and hosted locally using Tomcat v8.5 server.
* To use the @GET,@PATH or similar tags Jersey JAR files were included.

### Service 1

Decimal to Binary Conversion

![](https://github.com/sibicramesh/ASE_ASSIGNMENTS/blob/master/Lab_8/Documentation/Service_1.jpg)

### Service 2

Binary to Hexadecimal Conversion

![](https://github.com/sibicramesh/ASE_ASSIGNMENTS/blob/master/Lab_8/Documentation/Service_2.jpg)

### MashUp of the above two services(Server-Side)

* A new Class is created that Mashes Up the two services created. 
* The entire program is cropped to display in a single page(notepad).
![](https://github.com/sibicramesh/ASE_ASSIGNMENTS/blob/master/Lab_8/Documentation/Service_Integration.jpg)

The output is returned in **JSON**

![](https://github.com/sibicramesh/ASE_ASSIGNMENTS/blob/master/Lab_8/Documentation/JSON_1.jpg)

![](https://github.com/sibicramesh/ASE_ASSIGNMENTS/blob/master/Lab_8/Documentation/JSON_1_Response.jpg)

![](https://github.com/sibicramesh/ASE_ASSIGNMENTS/blob/master/Lab_8/Documentation/JSON_2.jpg)

![](https://github.com/sibicramesh/ASE_ASSIGNMENTS/blob/master/Lab_8/Documentation/JSON_2_Response.jpg)

### Parsing and Displaying in HTML Page

The JSON which is generated in the server is parsed into the HTML.

Code which shows the parsing of the JSON coded in **AnuglarJS**

![](https://github.com/sibicramesh/ASE_ASSIGNMENTS/blob/master/Lab_8/Documentation/AngularJS.jpg)

HTML Page

![](https://github.com/sibicramesh/ASE_ASSIGNMENTS/blob/master/Lab_8/Documentation/Parse.jpg)

**UI** is created to improve user interactions by making colors attractive.

![](https://github.com/sibicramesh/ASE_ASSIGNMENTS/blob/master/Lab_8/Documentation/App_1.jpg)

![](https://github.com/sibicramesh/ASE_ASSIGNMENTS/blob/master/Lab_8/Documentation/App_2.jpg)

![](https://github.com/sibicramesh/ASE_ASSIGNMENTS/blob/master/Lab_8/Documentation/App_3.jpg)

## Question 2:

Write at least two suitable Junit Test cases for the classes created.

## Answer

### Service 1 Junit Testing
![](https://github.com/sibicramesh/ASE_ASSIGNMENTS/blob/master/Lab_8/Documentation/Test_1.jpg)

![](https://github.com/sibicramesh/ASE_ASSIGNMENTS/blob/master/Lab_8/Documentation/Test_1_Pass.jpg)

![](https://github.com/sibicramesh/ASE_ASSIGNMENTS/blob/master/Lab_8/Documentation/Test_1_Fail_1.jpg)

![](https://github.com/sibicramesh/ASE_ASSIGNMENTS/blob/master/Lab_8/Documentation/Test_1_Fail_2.jpg)

### Service 2 Junit Testing
![](https://github.com/sibicramesh/ASE_ASSIGNMENTS/blob/master/Lab_8/Documentation/Test_2.jpg)

![](https://github.com/sibicramesh/ASE_ASSIGNMENTS/blob/master/Lab_8/Documentation/Test_2_Pass.jpg)

![](https://github.com/sibicramesh/ASE_ASSIGNMENTS/blob/master/Lab_8/Documentation/Test_2_Fail_1.jpg)

![](https://github.com/sibicramesh/ASE_ASSIGNMENTS/blob/master/Lab_8/Documentation/Test_2_Fail_2.jpg)

