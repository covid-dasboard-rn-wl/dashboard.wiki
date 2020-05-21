# Summary

Today I made a significant addition to the homepage (Global Data) of our website. Specifically, I split the map section of the page into 2 even halves. One side is used as the map while the second side I re-formatted as a "control panel" in order to add the sequential search canvas, the map buttons for each of the data categories, and I made room to implement a "stat card" section which displays the global leaders in confirmed, recovered, and deaths for COVID-19.  

This task involved immense amounts of troubleshooting with CSS in order to get the perfect paddings, margins, and sizes of each HTML element in the control panel. I too made sure to color code much of the buttons and cards accordingly to their color in other instances on the webpage.

# How

1. The first step to reformat this section of the page was to split the map section into 2 different <div>(s) using the flex CSS property. One section is for the map and 1 is for the control section.
2. Next, I customized with CSS and added the 3 buttons used to change the data on the map. I specifically customized it according to the style of the website and the colors of the markers on the map.
3.Then, I added 3 stat cards that show the world's leaders in each data category as a row on the control panel. This was done using the Math.max JS function that prints the highest integer of a dataset for confirmed, recoveries, and deaths.
4. Finally, I placed my pre-existing sequential search into canvas, buttons, select option menu, and search bar at the bottom of the control section to the right of the map. Using CSS, I customized this to fit the style of the page. 

# Final Product

![](https://covid-dasboard-rn-wl.github.io/dashboard/images/reformat.png)

# Time and Resources

For this task, it took quite a while to get the right proportions for each HTML element in the map and control section. This is why this task took around 1 hour and a half. Per the CSS around the website, I used W3 schools and their example website and custom button pages. For the Math.max function, I worked with Mr. Hoel to get it working.

# Code Segments

This code segment shows the CSS of splitting the control section into 3 separate sections for the 3 stat cards that sit horizontally on the same row.

`.side2 {
  -ms-flex: 32%; /* IE10 */
  flex: 32%;
  background-color: #021018;
}
// create the second side to be 2/3 of the section's length
/* Main column */
.main2 {   
  -ms-flex: 68%; /* IE10 */
  flex: 68%;
  display: -ms-flexbox; /* IE10 */
  display: flex;
  -ms-flex-wrap: wrap; /* IE10 */
  flex-wrap: wrap;
}
//place 2 divs inside the main2 section that are each 50% of the main2 section to create 3 even cards
.middle2 {
  -ms-flex: 50%; /* IE10 */
  flex: 50%;
}

/* Main column */
.right2 {   
  -ms-flex: 50%; /* IE10 */
  flex: 50%;
}`

This code segment shows an example of how the Math.max function works

`var paragraph = document.getElementById("wcard1");
 var max = Math.max.apply(Math, data.map(function(o) { return o.Deaths; }))
 paragraph.innerHTML = max;`

### Main Contributor: Rahul