# Summary

Today's work period was completely dedicated to the creation of my first graph using a for loop. It was extremely important that I refreshed myself on how to construct any graph referencing data using a for loop. Getting this task done early on will allow me to apply this code towards the creation of numerous other graphs on my website using an algorithm.

As an example of this algorithm utilizing canvas and an external JSON file, the first graph I made was a Canadian COVID-19 graph displaying the confirmed cases for each province represented through a canvas rectangle. Beside the rectangle, I additionally used the for loop to write text and numbers on my canvas using the referenced data file.

# How

The steps to create this Canadian based data graph were to:
1. Create a canvas tag on your webpage and set its height and width accordingly to your preference. Mine was 600 x 600. 
2. Using the 3 elements of a for loop, code the for loop to search for an element in the data called "province."
3. Create an if statement that does an event if province is equal to Canada
4. Inside the if statement, draw on the canvas, a rectangle for every "province" which is in Canada, and set the width as a value relative to the number of confirmed cases in the province.

# Final Product

![](https://covid-dasboard-rn-wl.github.io/dashboard/images/provsgraph.png)

# Time and Resources

This task was quite straight forward given that we have learned this type of canvas algorithm previously in Unit 2. Thus, this task only took around 25 minutes. It specifically took 20 minutes to get the for loop working while it took 5 minutes to troubleshoot the width of each rectangle relative to the number of confirmed cases. 

As per resources, I used previous lessons taught through Gameof5 to assist in my creation of the for loop. I additionally needed to use the JSON file that obtains all the data related to COVID-19. Overall, the difficulty of this task does not take away from its extreme importance for the remainder of my webpage.

# Code Segments

This code segment shows the full for loop and if statement I used for this graph.

`var c = document.getElementById("mycanvas2");`
        `var ctx = c.getContext('2d');`
        `var y = 10;`
        `for (province=0; province<data.length; province++){`
            `if (data[province]["Country_Region"] == "Canada") {`
                `ctx.fillStyle = "red";`
                `ctx.fillRect(10,y, data[province]["Confirmed"]/90,50);`
                `ctx.fillStyle = "black";`
                `ctx.font = "10pt Times";`
                `ctx.fillText(data[province]['Province_State'] + " " + data[province]["Confirmed"], data[province]["Confirmed"]/90 + 15,y+28);`
                `var y = y+60`
            
            `}`
        `}`

### Main Contributor:  Rahul