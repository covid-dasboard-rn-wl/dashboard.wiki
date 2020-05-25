# Color Scheme

### What

The first unexpected change that we made as a partnership was that we explored with changing the color scheme. We specifically shifted away from the generic color scheme such as in the white base map layer and we moved towards a color scheme that matched a new sleek, modern and unique base map layer that we chose. For us, our color scheme was built around the 2 shades of blue found on the base map layer titled Midnight Commander on the leaflet website. We also used orange on all graphics to represent deaths, light blue to represent confirmed cases, and finally pink to represent recovered cases.

### Why

The main reason why the color scheme changed was that we wanted to experiment, explore, and maximize the Leaflet mapping library. We quickly realized the potential of changing the base layer of the map as a way to more effectively communicate data, information, and facts at the same time in a creative and unique dashboard. As a result, we changed the base map layer. This enabled and forced us to change the entire color scheme of the website into a dark and cool color scheme in which all colors are able to complement each other to create a non-distracting effect on the dashboard that is neither too vibrant or too boring.
 
# Choropleth Map

### What

Next, as a partnership, we decided to create a choropleth map on the Canadian data page. Utilizing Mr. Hoel's tutorial, we were able to create a map for each different data type such as confirmed, recoveries, and deaths only for Canadian data. A choropleth map allows the user to view data on a map through the basic shading of GEOJSON polygons with customizable and stylistic features. On our dashboard, these maps are activated with the click of a button. Fortunately, we were too able to change this feature to go the extra mile into creating a choropleth map for confirmed cases, recoveries, and deaths for all provinces in Canada. Each different map was indicated by utilizing a different color.

### Why

Aside from having this lesson and skill taught by Mr. Hoel during class time, this method of communicating data had its own strengths which influenced our decision to implement it onto our Canadian data page. Primarily, we thought a shaded choropleth map would be extremely effective in displaying visual information on a specific region. Specifically, it has more potential for an enhanced user interface since it displays data clearly on a color-coded map as opposed to little markers and dots as shown in the other leaflet map for each region. Finally, this map format was a good way to vary the presentation method throughout the website as we felt it may have gotten a little repetitive to only display the map using Leaflet circle markers.

# Canadian Data and Global Data Pages

### What

At first, when we started this project when using HTML, CSS, and JS, as partners, we got started to carry out an idea to create a "tab" design on the homepage of our dashboard that allows the user to toggle between global data and Canadian data without using a navbar or opening a new external page. This was one of the first things that we intended to do as we developed our dashboard. However, now as you may see, as we began to code this aspect, it was immediately changed. Currently, in the prototype, the global data and Canadian data pages are evidently separate instead of being neatly organized and constructed on one singular page. Each page obtains a map along with 2 graphs and a small caption relating to the data on the page.

### Why

The reasoning behind this decision had to do with practicality and the actual logistics of a dashboard at this level. Firstly, as partners, we most importantly realized the immense challenge of creating this "tab" design as intended. We saw that it would be extremely challenging to change the entire content on a page with one click of a button without using a navigation bar which would inevitably access a different external page. As we started to gather content onto our homepage, this idea became more and more unrealistic due to our current programming levels. Additionally, as a requirement or goal as a 3-page website for us, we figured that if we communicated all major information, statistical data, and graphics onto one well-organized page, my final product would not be balanced at all. It would create an unbalanced webpage in which it is extremely content-heavy on one page, while the next may lack programming, graphics, or interactivity. Furthermore, this would leave us undecided on a third page to our website due to us crowding one page will all the information we want on our 3-page dashboard. Thus, in all we thought it was a significantly better decision to spread out all information and programming topics across 2-3 pages as opposed to 1 overloaded page that may be difficult for the user to navigate across.

# Time Series Graph

### What

Next, as a quite significant change to our dashboard along the way, we decided to add a "time-series graph" as a way to express both global and Canadian confirmed cases throughout 2020 for bars representing every 4 days. Using the canvas tag, a for loop, and an externally downloaded JSON file from GitHub, we were able to communicate an abundance of data in a new and unique way that both of us had not previously thought of before starting to build the dashboard. During the process of making our dashboard, we intended to only use the data found on the Johns Hopkins GitHub, however as we neared the deadline we saw how restricting the data set was when communicating it through maps or graphs.

### Why

Mainly, our dashboard underwent this change due to our need for a differentiating aspect of our website. Prior to this, our website had quite generic data and graphics relative to the rest of the dashboards. The dashboard obtained a few graphs along with the substantial Leaflet maps with markers restrictive towards the Johns Hopkins Data. Adding this new time-series graph allowed me to view the same type of data in a different way from a new source and dataset and a new perspective on the world's situation with COVID-19. For the audience, it provides a surprising graphic that engages them in the topic. Although the graph is stagnant, I thought it was a creative addition to the dashboard used to enhance the user's experience through providing them with more data, information, and facts on both the global and Canadian page.

# Map Control Panel

### What

For the last significant change to our dashboard, Will and I reformatted our homepage or Global data page into creating a more organized and neat "control" panel allowing the user to easily navigate through the map utilizing the various controls found to the right of the map in a small division (div). This newly added control panel obtains the 3 color-coded buttons used to switch the data displayed onto the map, 3 useful data cards displaying the highest country in deaths, recoveries, and confirmed cases, as well as the sequential search bar which is accompanied by its select option menu and canvas on the global data page. Previously, we had planned for most of these elements, such as the buttons and the canvas search to be placed under the map, however, now we found a way to more effectively make use of the screen space into creating a more organized and coherent webpage.

### Why

Simply, we did this because this change allowed for the user to easily navigate through a neat, readable, and extremely organized webpage. As a partnership, we thought it was important to create this "control panel" since it would be an extremely powerful and useful tool for the user to control their own experience using interactive programming functions and buttons on a more advanced user interface. In comparison to before the panel's implementation, the webpage would have been harder to operate and navigate through given a collection of disconnected buttons, select option menus, and canvas tags. However, now, the panel is able to coherently control the graph as it seems each function and program is working together as a collective and related set of buttons, search bars, and select option menus.

# Updated Data

### What

When we first started to work through this project, Will and I used the (at the time) most up to date and relevant data from the Johns Hopkins GitHub. This was known as the April 20, 2020, JSON and CSV file for COVID-19 related confirmed cases, deaths, and recoveries. It was utilized for all our maps, graphs, and stat cards that reference the data in order to display information. However, as we neared the deadline, we began to restructure our dashboard around more recent data specifically from May 20, 2020. 

### Why

As you may expect, we updated the data simply because the April data became old, out of date, and irrelevant. As time progressed, so did the world's response to COVID-19. There were obviously additional confirmed cases, recoveries, and deaths for all countries around the world and especially Canada for the purpose of our webpage. Using an outdated datasheet would possibly make our webpage useless and without a purpose. For the audience, much of the data would not be helpful in informing the public on specifically the current situation around the world regarding COVID-19. 