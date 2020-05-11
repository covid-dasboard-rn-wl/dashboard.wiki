# Summary

Today was an extremely productive day as I made many minor changes to our dashboard's homepage. Firstly, I finally got every CSS external style sheet working with each of our 3 pages onto our website. These style sheets are vital for the future of our project if we want to collaborate together to completely style our website in an organized manner. Next, I made minor changes to the leaflet map. During this work period, I began to customize the tool-tip of the popup by changing its color to ensure my webpage is a little more unified when implementing our color scheme. Unfortunately, I was only able to find a minor change to the popup's color as I changed the color of the bottom part of the popup using CSS. 

Finally and most importantly, I was able to accomplish Milestone 4 or Milestone Manitoba which revolved around creating our first graph using Canvas. For our dashboard, I used a .JSON file of our April COVID data in order to essentially create a sequential search with an input box to search for a country's recovered cases. The recovered cases would then be displayed in the form of "bars" or rectangles drawn on the canvas. 

The JavaScript code I made today is to act as the base and foundation of an important algorithm that may be used repeatedly on my website. In the end, I got the main function working as today I was not focused using CSS to make the canvas or my website look significantly better. A clear next step is to focus on making the canvas graph organized and unified with my web page's layout using CSS.

# How

The steps to create a Canvas bar graph using a sequential search function follows this outline:
1. Converted 4-21-2020.csv data to a .JSON dataset and set all data as a variable in the document. Then, extremely important, I linked this file to the top of the document in the "head" section.
2. Created an entry or input box and button for the user to enter any place that they would like to see COVID data of.
3. Created a function attached to the entry bar that searches through the JSON data and prints the amount of recovered patients for the specific area searched.
4. Created a canvas tag in the body of the document. Used the script tag and the sequential search function to create a rectangle or bar in the graph whose length depends on the number of recovered patients from a certain region entered by the user.

# Final Product

![](https://covid-dasboard-rn-wl.github.io/dashboard/images/seqsearch-canvas.png)

# Time and Resources

Today's task took about an hour. It was a little challenging at times as I needed a little refresher using W3 Schools and Mr. Hoel's tutorial.

# Code Segments

This first code segment will show you how to create an entry bar, an empty canvas, and a button located next to each other.
`<input type="text" id="mysearch"><button onclick="goSearch()" id="btn">submit</button>
        <canvas id="mycanvas" width="600" height="110" style="border:0.5px solid darkgray; padding-left: 15px;"></canvas>`

This next code segment will show you how to print data using a sequential search that goes through a JSON file on an "onclick" event from a button


`function goSearch() { var myinput = document.getElementById("mysearch").value;
        var resultsdiv = document.getElementById("results");
        for (country=0; country < data.length; country++) {
            if (myinput == data[country].Combined_Key) {
               document.getElementById("results").innerHTML = "In " + data[country].Admin2 + ", there are " + 
                data[country].Recovered + " people recovered from COVID-19.";
                break;   
            }  } }  
    `

This final segment shows how to use data from the JSON file to draw a rectangle on a canvas.
`ctx.clearRect(0,0,1000,200);
                ctx.fillStyle = "red";
                ctx.fillRect(10,25, data[country]["Recovered"],50);
                ctx.fillStyle = "black";
                ctx.font = "15pt Times";
                ctx.fillText(data[country]['Province_State'], 20,58);`

### Main Contributor: Rahul