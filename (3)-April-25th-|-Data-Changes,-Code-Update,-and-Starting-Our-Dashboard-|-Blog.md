# Summary
Today was a solo work period where we made fixes to our code and data in order to keep it timely and caught up. Most importantly, we got our actual dashboard webpage files up and running onto our repository with the help of Mr. Hoel's GitHub. Whilst getting our dashboard set up, we decided to experiment with using more recent data to model our imported map. Previously, the data file selected was the one used in the March data from Mr. Hoel's tutorial however due to COVID-19's dataset constantly changing and its numbers increasing, ensuring that the data is up to date will be a priority for having a well-designed dashboard. This process, however, involved a change in the change.py code in order to compensate for the changed data format on the John Hopkin's GitHub.

# How

1. Downloaded all three files from Mr.Hoels Github. This included a convert.py, index.html, and a COVID .csv file.
2. Then, to replace outdated data, we downloaded a recent data set (.csv) from John Hopkins Github (April 21, 2020)
3. Edited the convert.py file to read the new and updated data from 04-21-2020. This accounted for the change in formatting on the new .csv file in the John Hopkins GitHub. Specifically, we had to change the index numbers for each item in the .csv data file using convert.py.
4. Then, we used convert.py to obtain and download a leaf.txt file from terminal that would have all data points that belong on our map.
5. Using the leaflet file and the index.html file, we were able to print the recovered data bubbles onto the map.

#  Final Product

![](https://covid-dasboard-rn-wl.github.io/dashboard/images/apr25.png)

# Resources

Here, Mr. Hoel's recent videos on how to get updated data files onto our dashboard were extremely helpful and useful.

### Main Contributor: William
