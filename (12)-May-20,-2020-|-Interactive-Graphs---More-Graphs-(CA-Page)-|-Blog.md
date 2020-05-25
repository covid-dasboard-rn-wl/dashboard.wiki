# Summary
Today I added more content onto my Canadian page by adding a Time series graph and a leaders graph similar to the home page but this time with Canadian Data. Since this page is focused on the Canadian situation of Covid-19, the leaders graph did not contain country names but rather the names of Canadian provinces and territories. This meant that the code needed to search for provincial names only, although this was easy. Another troubleshoot was the time-series graph. I needed to find a new data set specifically for a Canadian Time series graph and hence the file  canadatseries.json. I wanted to make the graphs interactive though so I took the leaders graph and decided to add additional buttons to change the data displayed. The buttons were recovered, deaths and confirmed, each differently color-coded and drawn
#How
1.Download canadatseries json file from internet and data wrangle.
2. Use for loops and take the tseries json data and draw a graph axis and bars
3. Data wrangle the John Hopkins data in order and create a function to display provincial leaders of confirmed cases of Covid-19 on a canvas bar graph
4. Repeat step 3 for deaths and recovered data
5. Create buttons that call the functions created in steps 3 and 4 using onclick
6. Format, format, format using CSS

# Final Product

![](https://covid-dasboard-rn-wl.github.io/dashboard/images/canadagraph.png)

# Time and Resources
This task took a good amount of time but due to my past experiences in creating graphs using canvas and for loops, this task proved to be quite "elementary",
#Code Segments
Below is an example code of the Leaders graph. To create the buttons simply copy and paste and make minor edits.

 
        var c = document.getElementById("mycanvas3");
        var ctx = c.getContext('2d');
        ctx.clearRect(0,0,600,600);
        var y = 10;
        for (province=0; province<data.length; province++){
            if (data[province]["Country_Region"] == "Canada") {
                ctx.fillStyle = "#85ded1";
                ctx.fillRect(10,y, data[province]["Confirmed"]/80,50);
                ctx.fillStyle = "darkgray";
                ctx.font = "10pt Times";
                ctx.fillText(data[province]['Province_State'] + " " + data[province]["Confirmed"], 560,y+28);
                var y = y+60
            
            }
        }
          }

# Main Contributor : Will
