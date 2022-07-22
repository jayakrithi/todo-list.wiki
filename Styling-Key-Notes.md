# Styling-UI

* Make sure you have a 
  * Header 
  * Body 
  * Footer 

* For the Header, make sure you have a Navigation bar using <nav>.
  
Keep in mind of the two important bootstrap easy nav tools : 
* `` navbar navbar-expand md navbar-dark bg-dark`` : this is used for expanding all the contents across the navigation container (It will be alligned to left once its done)
* ``navbar-nav navbar-collapse justify-content-end`` : This is for putting the contents to the right side of the page. 
* When you define Link className as nav-Link it will not have the blue hyperlink rather a simple hover functionality. 
* For footer if you want the text at the bottom to be greyed out say use `` text-muted`` className. 
* Make sure every one of your links lead to a new page and for that what you have to do : 
  * Add routes to the specific paths 
  * Add ``Link className = nav-link ``

* If you want a warning alert message pop up (say after you type in the wrong password), then you could type a div className like 
  `` <div className = "alert alert-warning"> Invalid </div> ``
  For you to get the warning message box pop up. 
  * Make sure you enclose every div into a container as much as possible - it makes it really easier. 
  * To format a table just when you are starting off - you can assign the table to a className called table and enclose the entire thing inside a div container. 