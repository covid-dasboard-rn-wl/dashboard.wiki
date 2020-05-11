# Summary

Today was an extremely productive day as I made many minor changes to our dashboard's homepage or index.html page. Firstly, today I finally got every CSS external style sheet working with each of our 3 pages onto our website. As of now, we have a home page, an about page, while the last page is still undecided, however we are likely to make it an informative page surrounding the basics and "History" behind COVID-19. These style sheets are extremely vital for the future of our project if we want to collaborate together to completely style our website in an organized manner. Next, I made minor changes to the leaflet map. During this work period, I began to play with many of the map's settings as I wanted to find a way to customize the tool-tip of the popup by changing its color. This would ensure that my webpage is a little more unified when we implement our color scheme. However, in the end, I was only able to find a minor change to the popup's color. Specifically, I changed the color of the bottom color of the popup using CSS to customize an HTML attribute. 

Finally and most importantly, I was able to accomplish Milestone 4 or Milestone Manitoba which revolved around creating our first graph or set of data that is not a map. For our dashboard, I used a .JSON file of our April COVID data in order to essentially create a sequential search with a input box to search for a country's recovered cases that would display using rectangles on the Canvas. The code I made today is to act as the base and foundation of an important algorithm that may be used repeatedly in my website. In the end although, I focused only on getting the function working as I did not focus on styling anything yet. A clear next step for this process is to focus on making the canvas graph organized and unified with my web page's layout.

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





### Main Contributor: Rahul