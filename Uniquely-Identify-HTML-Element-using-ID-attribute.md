lets see how to Uniquely Identify HTML Element using ID attribute

HTML provides us with an attribute called ID for this purpose. 
we can ID to give styles to elements .

Lets use to ID to styling our element.
<head> 
#color-section1
{
background-color : red ; 
}

#color-section2
{
background-color : blue; 
}

#color-section3
{
background-color : green; 
}

.section
{
height: 500px; 
width: 100%;
}
 <div class = "section" ID = "color-section1">
<h1> Landing Section 1 </h1> 
</div> 
<div  class = "section" ID = "color-section2>
<h1> Landing Section 2 </h1> 
</div> 
<div class = "section" ID = "color-section3">
<h1 > Landing Section 3 </h1> 
</div> 

now what happens is all three landing section have same width , height but different background color which has been given through ID. 

HTML element can have both ID and class at a time. 

Now we can use ID to bookmark elements.Lets see how to do that.

suppose 

<ul>
<li style = "display: inline" > <a href="index.html/#color-section1" > section1 </li>  
<li style = "display: inline" > <a href="index.html/#color-section2" > section2 </li>  
<li style = "display: inline" > <a href="index.html/#color-section3" > section3 </li>  
</ul>





