# Summary

Today, I got numerous things done for our dashboard. Firstly, something less noticeable is that I switched our sequential search graph to display confirmed cases opposed to recovered since there were significantly more countries that obtained confirmed data relative to recovered data. Next, I implemented the color scheme that Will and I are going to use going forward on all 3 of the webpages and onto the base layer for our map. The new map layer's color is known as Midnight Commander. However, our overall scheme is made up of mainly gray and white in addition to vibrant cool and warm colors that are included on our stats and map. Next, as a way to compliment my map and color scheme, I got started on some "at-a-glance" data which shows brief stats of the global pandemic. I made these stats with vibrant colors and CSS Cards placed just above the map.

Finally and most significantly, I created 3 map buttons that completely function. When clicked, it will change the data displayed on the map. Depending on the button clicked, it will either switch the leaflet markers on the map to recovered, deaths, or confirmed cases. This greatly increases the user interface and the amount of data available to the user. For us, this feature was a necessity for a decent map.

# How
Due to the variety of things accomplished today, I will only be explaining the process of our most significant addition to the dashboard which was the 3 buttons that switched the data displayed on the map.
1. Firstly, you must create 2 more convert.py files. Each file converts your .csv data file to different leaflet markers to be displayed on your map. For example, one file will convert the data to recovered markers while the other one will convert the .csv file to confirmed cases around the world. We do not need 3 since we have already made a "deaths" button previously.
2. In each Python file, you must change the color of the markers to differentiate each file's data from the other data types. Then, you can run your Python program for both files. Now you have 2 leaf.txt files; one has recovered leaflet markers while the other has confirmed markers.
3. In our index.html file, create 2 more buttons under your map that sit next to your "deaths" button. One button is to show recovered data while the other is to show confirmed cases.
4. Create a JS function for each of the buttons. These buttons do 2 actions. First, it uses the "clearlayers" function to clear the map, then, you must copy all leaflet markers from your leaf.txt files in order to print all corresponding markers to the map for the data category.

# Final Product

![](https://covid-dasboard-rn-wl.github.io/dashboard/images/colormap.png)

# Time and Resources

For this task, I used my previous knowledge on our convert.py file provided by Mr. Hoel, I used StackOverflow to find how to clear a leaflet marker, and I used W3 schools for creating the stat cards. Per time, this task took around 1 hour 35 minutes. It was especially tough to get all the formatting correct on the dashboard for the stat cards and for the color scheme. It took 5 minutes to adjust my sequential search code, it took 5 minutes to update the map layer, it took 25 minutes to change the color scheme, it took 30 minutes for the stat cards, and 30 minutes for the 3 added buttons below the map.

# Code Segments

This code segment will show how to create a button and the corresponding JS that will clear the map and print a few markers.

`<button onclick="recover()" id="recover">recovered cases</button>`
`<script>`
`function recover() {`
        `layergroup.clearLayers();`
        `L.circle([64.9631,-19.0208],{color:'#c985ac',fillColor:'#c985ac',fillOpacity:0.5,radius:7085}).addTo(layer `
        `group).bindPopup('Iceland : 1417')`
        `L.circle([39.8283,-98.5795],{color:'#c985ac',fillColor:'#c985ac',fillOpacity:0.5,radius:1175000}).addTo `
        `(layergroup).bindPopup('United States: 235000')...`
`</script>`

### Main Contributor: Rahul