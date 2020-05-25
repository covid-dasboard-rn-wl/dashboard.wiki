# Summary

Today was our second milestone (MS-2) with a focus on navigation and creating multiple pages in our dashboard. We plan to create 2 data-oriented pages while we would like to create 1 page in which is more brief and concise. Specifically, we would like 1 page to have global data and display maps and graphs relating to confirmed, recoveries, and deaths according to global cases, while in the next data-oriented page, I would like to have a Canadian data page. As per the final page, I intend for it to be about the page. It will provide a brief summary of the website while it is able to provide the resources used for the creation of the page and some charitable organizations as a way that the audience can help others in a time of crisis.

When creating the navigation bar, it introduced several new styles that I look forward to continuing to use throughout the 3 page dashboard. To be specific for much of the style shown on the navigation bar, I used an imported Bootstrap link. 

# How

To create the navigation bar, here are the steps.
1. In the head section of your code, paste the link of an imported Bootstrap in which matches the intended style of the website at the top of the document
2. As you read over and understand the code, you can start to place in your own links, titles, and the onto the dashboard.
3. Using CSS and HTML, put an image onto the navigation bar and make it small enough to fit on the bar to the right proportions while still being able to visible and noticeable to the audience.
4. Make any final CSS adjustments to the code in order to fiddle around with it to customize it to perfection.

# Final Product

![](https://covid-dasboard-rn-wl.github.io/dashboard/images/navigation.png)

# Time and Resources
Again, only Gameof5 and Mr. Hoel's in-class lesson was the only resource used here. In all, this task took around 30 minutes to complete as not much new code was really added since only adjustments were made to the pre-existing bootstrap code that was provided.

# Code Segments

This code segment displays some of the built-in Bootstrap styles that were added to the navigation bar along with our links to our own 3 pages.

`div class="col-sm-4 offset-md-1 py-4">`
          `<h4 class="text-muted">Pages</h4>`
          `<ul class="list-unstyled">`
            `<li><a href="index.html" class="text-muted">Global Data</a></li>`
            `<li><a href="about.html" class="text-muted">About</a></li>`
            `<li><a href="page3.html" class="text-muted">Canadian Data</a></li>`
          `</ul>`
        `</div>`

### Main Contributor: Will