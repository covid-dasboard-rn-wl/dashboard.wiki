# Summary
Today I began the development of our third page, the Canadian Data page. I made significant additions to this page by creating the Cloropleth map that is used on the page. Specifically, I created a choropleth map through Mr.Hoel's tutorial and then added three buttons to allow the user to identify the data they were viewing whether this was deaths, or confirmed cases. This task involved a lot of troubleshooting with the data and the choropleth map especially because the data we had been using was updated and formatted differently than the index numbers on Mr.Hoels code. This was an issue that was quickly resolved after troubleshooting though. A large problem with this task was the padding and margins in between the map, buttons and rest of the page.

# How

1. The first step is to go to Gameof5 and follow Mr.Hoel's choropleth map tutorial
2. After completing the tutorial, you should have an Index.html and a geojson file. I then took the code needed from the index.html file (the script) and added it to my current page 3 file for github.
3. I customized the map and formatted with CSS to get the colors and margins perfect
4. I went back into the convert.py to reconvert a geojson for both recovered and deaths.
5. Using the new geojson files I was able to create 3 buttons that change the maps data making it more interactive for the user
6. Add in COVID-19 Canadian stats cards at the top of the page using CSS and HTML
7. Add in the COVID-19 leaders cards under the buttons by using css and html

# Final Product

![](https://covid-dasboard-rn-wl.github.io/dashboard/images/chloro.png)

# Time and Resources
This task was a long task and took a couple of hours however the finished result is beautiful and definitely worth it. I decided that I wanted to get as much done on my page as possible so the time spent was predicted.
# Code Segments

The code below is the changed index numbers for the data

`provs = []`
`numdeaths = []`
`for line in datarows:`
    `templist = line.split(",")`
    `prov = templist[2].lower()`
    `country = templist[3].lower()`
    `confirmed = templist[7]`
    `deaths = templist[8]`
    `recover = templist[9]`
    `lat = templist[5]`
    `lon = templist[6]`

# Main contributor : Will