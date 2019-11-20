# Technical Report
The technical report provides a complete description of this your project. It extends and deepens the material that was prepared in the project proposal.
The Shiny Application presents the visualizations and a straightforward user experience. The Technical Report, on the other hand, presents the details. 
Your Shiny application and the README.md file on the GitHub Repository will each have a link to your technical report.

* Project code name: TECC-F
* Project title: The Effect of Climate Change on Food Prices
* Sierra McKissick (smckissick1@hotmail.com)
* Tyler Su (usrelyt@gmail.com)
* Ethan Hu
* Natalie Erjavec
* Affiliation: 

Info-201: 

Technical Foundations of Informatics 

The Information School

University of Washington

Autumn 2019

# 1.0 Introduction
## Problem situation: Describe the general problem situation, by answering these and similar questions: What is the setting of the problem? Who are the direct and indirect stakeholders (see the Envisioning Cards). What values and tensions are in play for societies and individual people? What are the general issues at stake? What policy and ethical elements bear on the problem? What other work has been done in this area? How are building on this work? Why do you care about this problem and what motivates you to work on it?

The stakeholders within this situation are the people who food prices are relevant to - those who have their quality of life or even survival fluctuate with food prices. The opposite stakeholders would be industries that affect those prices. Their values and quality of life over profitability may be in direct contrast with each other. It is the policymakers’ task to determine whether limiting industries or risking people’s livelihood are the beneficial choices for their constituency.

## What is the problem? Given a description of the problem situation, what is the specific problem? Aim for a clear, concise, and interesting statement of the problem. 

There are varying levels of doubt about the effects or even existence of climate change. A typical counterpoint against climate change legislation is the fact that it limits industry, and by extension, the many affected by industry growth. However, these same people could suffer effects far outweighing those of industry limitation in the near future, yet the legitimacy of these effects is still struggling to be recognized in legislation.

## Why does it matter? Why does the problem matter? Why is it important? Who cares about it? 

If the scope of climate change extends to food prices, then many countries will find themselves at an extreme disadvantage in the global market, and citizens of those countries that depend on their natural resources for food could go hungry, heavily increasing the need for a solution to world hunger. While it is already prevalent in the United States that a discrepancy exists between reasonably priced food and its quality, this change would create yet another opportunity for companies to wedge a gap between the upper class and the middle and lower class, creating more divide than our nation already faces.

## How will it be addressed? In general, how will you address the problem? In general, what kinds of data wrangling and information visualizations will be used? In general, who is the audience for your work? 

Price records and temperature statistics within major cities in relatively similar climates can highlight any changes between the locations' average temperatures along with any similar trends that are found in the pricing of certain food commodities in the same time span. Monthly data will be used to account for seasonal price fluctuation, while various locations can serve to normalize data in the chance that local anomalies causes any possible observed changes. A steady increase in prices overall would point towards a long-term change influencing the production of food, thus driving the prices up. The data will have to be sorted to exclude observations in the two data sets that don’t fall under the same time span, in addition to any locations that aren’t used for the price comparison. The patterns revealed by the data will be for the general masses, however it is especially important to powerful food corporations and legislators to help them understand the impact of global climate change in our immediate future.

# 2.0 Research questions 

Given the problem situation and your discussion of the problem, what are the research questions that you tackle? Research questions are specific, tractable, and interesting.

* Is the price of food in major cities affected by global temperatures?
* Will climate change be a factor in raising food prices?

# **3.0 The data set(s)**

## Climate Change
    The data set was created by Berkeley Earth, who published it to allow people to form their own opinions about climate change by viewing the raw data themselves. This data set was found on Kaggle, having 1,048,576 rows or observations. Each observation has the city, country, longitude and latitude, date, average temperature, and average temperature uncertainty.

## Global Food Prices
    Created by Jacob Boysen, this data set describes various commodity price changes throughout the last decade. The information for each observation includes the country, state, city name, commodity name, market type, unit of measurement along with an identification code for each. There’s also a currency name and amount, month and year. The data set was found on Kaggle, having 743,915 observations. 

Describe the strengths and weaknesses of the data set. 

* A strength is that both data sets are comprehensive, with very little missing values. The columns they do have are very consistent in their values. 
* A weakness is that cities are the only locations considered, showcasing the impact of this global phenomenon for only a certain group of people. The cities included in these data sets also must overlap, otherwise no trend between temperature and price can be made. In addition, climate change is a slow process, and our specific data set for food prices spans many locations but only dates about a decade back.

## Data wrangling. You discuss how you organized and cleaned your data. How did you reshape your data? How are missing values handled?
 Lima, Peru and Delhi, India were the locations picked for our first visualization, comparing the prices of maize and mustard oil respectively. Missing values were omitted.
You refer to the appendix: Data Dictionary.

# 4.0 Information visualizations

We decided to use a scatterplot for a line of best fit. There are a lot of aspects that make an interconnected value difficult to read, such as seasons. A visualization that uses interconnected values will look cluttered as the seasons change. Using a line of best fit, a general pattern can be visualized.


# 5.0 Technical description of Shiny application

(1) How was the data loaded (e.g., .csv file, API, etc.)?
Both data sets were downloaded as .csv files

(2) What major libraries did we use?
Shiny for displaying the project on the webpage
* Dplyr for shorthand
* GGPlot for plotting
* Plotly for interactive plots

(3) How was the code organized?

* app.R stores the Shiny App itself.
* Data folder contains the 2 dataframes to analyze
* P2analysis.R wrangles the data from dataframes
* Readme.md displays links to the project proposal and technical report

 (4) What questions, if any, will we be answering with statistical analysis/machine learning?

Primarily the research questions. Since we are testing the correlations between temperature and food price, we will need to be able to find a line of best fit. However, we will not be using machine learning to do this, as statistical analysis functions in R are not dynamic enough to be considered machine learning.

# 6.0 Conclusion

In the project, we found ourselves wanting to compare many different types of crops in order to get a better picture of the effects of climate change, however, were unable to do so because of time constraints. In addition, comparing different times of the year, as opposed to solely June 1st of each year, would have also provided us with more credibility. At the same time, we believe that our consistency among variables such as time of year and crop are what makes the project reliable and appeals to the ease of readability for the user. From this, we learned how to apply Shiny to real-world scenarios and get results. From here, one may want to pursue using a different data set for food prices that goes back further in time and provide more cities in Europe and North America in order to see a more accurate trend.

# References
[Earth Surface Temperature Data](https://www.kaggle.com/berkeleyearth/climate-change-earth-surface-temperature-data)
[Food Prices Dataframe](https://www.kaggle.com/jboysen/global-food-prices)



# Appendix 1: Data Dictionary

In this appendix you should describe the variables that make up your data set, including: The name of the variable, a description of its meaning, the data type, and the measurement type. 
![](https://i.imgur.com/5kOFkIX.png)

# Appendix 2: Reflections

In this appendix each team member should write a personal reflection on the project [> 150 words]. Topics might include: What you learned, what you found satisfying/frustrating, what you would do differently in the future, how the project positioned you develop your identity for coder, thinker, and innovator, and so forth.

Tyler:
    The data sets actually come together to create a visualization that captures what we were going for. I think that was the most satisfying part in the project so far, just having our concept validated by the data. I think there was potential to take this project into greater heights in regards to the problem it addressed and how we could’ve solved it, but I was mostly afraid of biting off more than we could chew. If I could, I’d like to do another project that’s similar to this one sometime down the line when I have the technical skill to perform data analysis at a more complicated level and find a topic that’s more relevant and personal to myself. If anything, this project thus far has contributed to my ability to think and cooperate in team environments, helping us proceed with a similar vision.

Sierra:
 
    In the beginning, it was difficult for me to work with Shiny. Creating a Shiny app with multiple pages and using formatting tools I had never used was certainly difficult. After a while, however, it got easier and easier to understand the program and use its many tools to enhance the project. On the other hand, I was unsure of how well our project would come together. While I loved the idea and the questions we were trying to answer, I wasn’t sure if it would be so easy to go through the data sets and actually find them. Spending more time with the data frames and learning how to use them was certainly a time-consuming but helpful experience. Overall, it was the data mining that I found most intimidating, not the use of a new package surprisingly. In the future, I think I would try to investigate my data sets a little more and look for more patterns to exploit so that I have more to talk about and show for my research.

Natalie:

    I found it satisfying creating the info visualizations. It was a lot of problem solving with a lot of trial and error, but it was quite rewarding to see the product. I also found it really satisfying because I structured the code with a lot of functions. Although this was initially more difficult to troubleshoot, it made it well worth it when I was able to get any data I wanted by using a single function with varying parameters. It made data collection much easier, and I was proud of efficiently organizing the code. One thing I found frustrated was getting the dates to arrange in chronological order as opposed to the semi-random order they currently are in. However, these will be easy fixes soon. This has helped me as both a thinker and innovator because I was able to create proper visualizations that I believed showcased the information the best. I also get excited to work on this project because it is so interesting to me, so it helped me see myself as more of a coder in the future!
    


Ethan:
    
In my opinion, the biggest hurdle within this project was management of Github. 4 separate branches were used, one for each team member, and a lot of pull requests were ineffective. A good portion of time was used to wrangle with Github and Git Bash. However, the difficulties with these two programs seem reflective of usage within the actual workforce, and I assume that the skills used to resolve these issues will be very useful later in my career. In addition, the forming meetings to work collaboratively was an enlightening experience, since interpersonal communication is a weakness of mine.

Appendix 3: Use of Envisioning Cards - Ethan

Envisioning Cards primarily helped us to be more critical of our project and data. Although the cards themselves are sparse in detail they focus on the unique aspects that specifically relate to information systems. For example, a card may say Direct Shareholders, in which part of the problem situation could be revealed: doubts against climate change are reinforced by economic interests, as environmental legislation limits short term economic growth. 
In addition, the “Environmental Sustainability” Envisioning card is at the core of our project. The goal of comparing the two data frames within this project is to encourage actions towards environmental sustainability within the project’s audience.

