# Summary

This was one of the last work periods for us as we near the final deadline. Today, I committed to 2 significant tasks. Firstly, I updated the JSON file used throughout my webpage to a May, 20, 2020 (05-20-2020) file in order to provide my audience with up to date and more accurate data relating to confirmed, recoveries, and deaths. Previously, I used a JSON file from late April which is not quite relevant towards today's current COVID status in May. The data was applicable to my leaflet map, my canvas graphs, my stat cards, and my sequential search.

Next, I added 2 more graphs (canvas) to the bottom of the page. For the first graph, I used a newly uploaded JSON file that shows a time series of all COVID-19 Confirmed Cases around the world each day. The graph specifically shows the daily progress of the confirmed cases since January all the way to May and it displays the world's status on flattening the curve. The second graph displays the top 9 global leaders for confirmed cases, recovered cases, and deaths relating to COVID-19 all over the world. To display all 3 data categories on the same graph, I used 3 buttons bound to each function or data category.

# How
Here are the steps to update the data on my page:
1. From the Johns Hopkins COVID-19 data, download the JSON file for 05-20-2020 data. Then, you must sort and wrangle the data in Excel, and open the JSON file in brackets.
2. Link the data file at the top of the head section of the HTML webpage.
3. Update the leafet data markers with the new data by running convert.py. This time however, you must change this file to open and read the 05-20-2020 file instead of the old April one.
4. Paste the leaflet.txt markers into your HTML document.

Here are the steps for the first graph which shows daily confirmed cases since January.
1. From GitHub, download a global time-series (Cases each day since January) JSON file of confirmed COVID cases and link the file at the head of the HTML document.
2. Using a for loop and canvas in the script section, draw a bar for each strand of data and each day data was collected data in the time series.
3. Use a for loop to draw the axis lines and labels for the graph. This can be done since each data label is the same amount of pixels between each other.

Here are the steps for the second graph which shows the top 9 countries for each data category relating to COVID.
1. Create the canvas tag for the second graph directly beside the first one.
2. Write 3 for loops. Each for loop finds the 9 highest integers for the associated data category and prints each value in the form of a "rectangle" on the canvas and the associated country the data is assigned to. Each bar's y value will increase each time the function loops through data, thus allowing the program to print 9 different bars. There will be one loop/function for confirmed cases, recoveries, and deaths.  
3. Bind Each function/for loop to a button. When clicked, the button should carry out the function to draw the highest 9 countries for the selected data category. There will be 3 buttons: one for confirmed, recovered, and deaths.

# Final Product

![](https://covid-dasboard-rn-wl.github.io/dashboard/images/graphs.png)

# Time and Resources

The main resources used here were the data resources found on GitHub from various users. In order to update the data on the entire page, I used [This Johns Hopkins Data File](https://github.com/CSSEGISandData/COVID-19/blob/master/csse_covid_19_data/csse_covid_19_daily_reports/05-20-2020.csv)

For the time-series graph, I uploaded a different data file form GitHub linked [Here](https://github.com/maxdevblock/covid-19-time-series/blob/master/json/COVID-WORLD.json). 

Per time, this task took around 2 hours. It took 30 minutes to update the JSON file used for the graphs, searches, and maps. This took a little longer than expected since I needed to update each of the convert.py files to read in the new file and generate new leaflet markers. Then it took 45 minutes for each graph because it was tough working out the logic behind each of the for loops for the axis labels and the functions for the buttons.

# Code Segments

This code segment is the for loop I used for the time series graph.

`var x = 0;
        for (confirm=0; confirm<data2.length; confirm++) {
            ctx.fillStyle = "#021018";
            ctx.fillRect(x,560,12,-data2[confirm]["Confirmed"]/9500);
            var x = x+17  
        }`

This code segment is an example for the JS behind one of the 3 buttons for the second graph titled World Leaders.

`  function cgraph() {
        var c = document.getElementById("mycanvas3");
        var ctx = c.getContext('2d');
        ctx.clearRect(0,0,600,600);
        var y = 30;
        for (leaders=0; leaders<data.length; leaders++){
            if (data[leaders]["Confirmed"] > 80000) {
                if (data[leaders]["Combined_Key"] != "New York City, New York, US") {
                    ctx.fillStyle = "#85ded1";
                    ctx.fillRect(10,y, data[leaders]["Confirmed"]/3600,50);var y = y+60
                }
            }
        }
        }`

### Main Contributor: Rahul

