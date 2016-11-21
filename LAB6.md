# **LAB ASSIGNMENT #6**

## Question:
Create a signup page with Basic details like First name, Last name, Image, Address etc.

## Answer:

Created Sign-Up page by myself and referring to some samples in Internet.

![](https://github.com/sibicramesh/ASE_ASSIGNMENTS/blob/master/Lab_6/Documentation/Sign-Up.jpg)

Sign-Up page filled with User details
![](https://github.com/sibicramesh/ASE_ASSIGNMENTS/blob/master/Lab_6/Documentation/Sign-Up_filled.jpg)

## Question:
Image should be populated by using Camera or Gallery.

## Answer:

Image was populated in **ImageView** tag in Sign-Up page layout.

### Using Camera:

Used Intent command **"ACTION_IMAGE_CAPTURE"** and Created **onActivityResult** method to display the captured image in ImageView tag in the layout.

![](https://github.com/sibicramesh/ASE_ASSIGNMENTS/blob/master/Lab_6/Documentation/Camera.jpg)

Image was captured using Camera actions
![](https://github.com/sibicramesh/ASE_ASSIGNMENTS/blob/master/Lab_6/Documentation/Camera_Click.jpg)

Captured Image shown in Sign-Up page
![](https://github.com/sibicramesh/ASE_ASSIGNMENTS/blob/master/Lab_6/Documentation/Pic_in_SignUp_Camera.jpg)

### Using Gallery:

Used Intent command **"ACTION_PICK"** to select the Image from Gallery.**onActivityResult** method was used to display the selected image in ImageView tag int he layout

![](https://github.com/sibicramesh/ASE_ASSIGNMENTS/blob/master/Lab_6/Documentation/Gallery.jpg)

Image was selected from Gallery
![](https://github.com/sibicramesh/ASE_ASSIGNMENTS/blob/master/Lab_6/Documentation/Gallery_Folder.jpg)

Selected Image was displayed in Sign-Up page
![](https://github.com/sibicramesh/ASE_ASSIGNMENTS/blob/master/Lab_6/Documentation/Pic_in_SignUp_Gallery.jpg)

## Question:
Address should be populated using Location Manager.

## Answer:

Address was populated in EditText tag in Sign-Up page.
* Latitude and Longitude of current location was retrieved by using **Android Location Manager**
* Address of the above Latitude and Longitude was retrieved by using **Google Maps API**

Coordinates of the current location are being retrieved which is shown as **Toast** message
![](https://github.com/sibicramesh/ASE_ASSIGNMENTS/blob/master/Lab_6/Documentation/Getting_Coords.jpg)

Address was filled Automatically
![](https://github.com/sibicramesh/ASE_ASSIGNMENTS/blob/master/Lab_6/Documentation/Address_Filled.jpg)

## Question:
After Signup, show an Activity named “Home” which has a Map with Custom Marker (Use the image from Signup form) at current location.

## Answer:

Home Activity was created which displays the Map with custom marker (i.e: Image from the Sign-Up page)
The image from the Sign-Up page was used as marker in Maps using "Intent".
Functions used:
* getParcelableExtra()
* putExtra()

![](https://github.com/sibicramesh/ASE_ASSIGNMENTS/blob/master/Lab_6/Documentation/Pic_in_Map_Camera.jpg)

![](https://github.com/sibicramesh/ASE_ASSIGNMENTS/blob/master/Lab_6/Documentation/Pic_in_Map_Gallery.jpg)

