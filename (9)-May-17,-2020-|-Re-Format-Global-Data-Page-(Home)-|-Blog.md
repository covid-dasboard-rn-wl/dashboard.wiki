# Summary

Today I made a significant addition to the homepage (Global Data) of our website that was completely focused on finalizing the layout of the webpage (CSS). Specifically, I split the map section of the page into 2 even halves. One side is used as the map while the second side I re-formatted as a "control panel" in order to add the sequential search, the canvas, the map buttons for each of the data categories, and room to implement a "stat card" section which displays the global leaders in confirmed, recovered, and deaths for COVID-19.  

This task involved immense amounts of troubleshooting with CSS in order to get the perfect proportions, paddings, margins, and sizes of each HTML element in the control panel. I too made sure to color code much of the buttons and cards accordingly to their style in other instances on the webpage.

# How

1. The first step to reformat this section of the page was to split the map section into 2 different divs using the flex CSS property. One section is for the map and 1 is for the control section.
2. Next, I customized with CSS and added the 3 buttons used to change the data on the map. I specifically customized it according to the style of the website and the colors of the associated markers on the map.
3. Then, I added 3 stat cards that show the world's leaders in each data category as a row on the control panel. This was done using the Math.max JS function that prints the highest integer of a dataset for confirmed, recoveries, and deaths and the associated country.
4. Finally, I placed my pre-existing sequential search along with the canvas that goes with the search, the submit button, the select option menu, and the search bar at the bottom of the control section to the right of the map. Using CSS, I customized this to fit the style of the page. 

# Final Product

![](https://covid-dasboard-rn-wl.github.io/dashboard/images/reformat.png)

# Time and Resources

For this task, it took quite a while to get the right proportions for each HTML element in the map and control section. This is why this task took around 1 hour and a half. Per the CSS around the website, I used W3 schools and their example website and custom button pages. For the Math.max function, I worked with Mr. Hoel to get it working.

# Code Segments

This code segment shows the CSS of splitting the map section into 2 different divs on the same row

`#map {
    height: 675;
    -ms-flex: 60%; /* IE10 */
    flex: 60%; 
}
#control {
    -ms-flex: 35%; /* IE10 */
    flex: 35%;
    padding-left: 20px;
}`

This code segment shows an example of how the Math.max function works

`var paragraph = document.getElementById("wcard1");
 var max = Math.max.apply(Math, data.map(function(o) { return o.Deaths; }))
 paragraph.innerHTML = max;`

### Main Contributor: Rahul