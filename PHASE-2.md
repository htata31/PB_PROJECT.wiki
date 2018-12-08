
                                  CS5540 - Principles of Big Data Management
                             A system to store, analyze, and visualize Twitter’s tweets
                                           Project Phase 2 Report

Team Details
1. Harish Tata – hthnv
2. Mastan Krishna Neeraj Padarthi – nmpkxr
3. Saran Akkiraju – saf2k

Submitted contents
1. Phase 2 report
2. Apache Zeppelin Json file
3. getTwitterTweets.py -ToGetTweets
4. Jupyter Testing output files
5. Zeppelin query and visualization Screenshots

Goal
* Design and implement your ideas using Apache Spark
* Figure out how to store the tweets in Spark SQL
* Write interesting analytic queries to explore and understand the data – at least 10 queries (must be different conceptually)
* Develop interesting visualizations (e.g., pie chart, heat map, bar graphs)

Phase 2
1. Tweet collection:
*  For phase 2, we have collected new set of tweets with key words related to 'IPL','Cricket','Yuvraj','Dhoni','Virat','Cricbuzz','Star Sports','Cricinfo','Yahoo Cricket','ESPN','NDTV Cricket','ESPN cricinfo' – in order to bring insights on the latest topics.
2. Jupyter - SPARK:
*  The Jupyter Notebook is an open-source web application that allows you to create and share documents that contain live code, equations, visualizations and narrative text

**Code to load tweet file into spark**
![](https://github.com/htata31/PB_PROJECT/blob/master/Phase2/Documentation/load_tweets.png)

**3. Apache – Zeppelin**

We have used Apache – Zeppelin to show the live demo of the SQL queries and also visualize the data in the real time

**Apache – Zeppelin Architecture**

![](https://github.com/htata31/PB_PROJECT/blob/master/Phase2/Documentation/Zeppelin_Architecture.PNG)

Ref: https://www.slideshare.net/KSLUG/kslug-zeppelin

* Apache – Zeppelin Installation
* Download the binary package with “all” interpreters and extract it in local.
* Go to bin -> Zeppelin.cmd in windows command prompt, to start the Zeppelin server.
* Once the server is started, goto http://localhost:8090 and click on the “Notebook” drop down and select -> create a new note
* In the top section, We have added introduction and brief note using “%md” - the markdown interpreter to insert the text

![](https://github.com/htata31/PB_PROJECT/blob/master/Phase2/Documentation/Description.png)


In the second section, we load the data into Spark and run the queries to obtain the results. The below screenshot explains this.


Now as the data is loaded and RDD is created for this, we run the queries

![](https://github.com/htata31/PB_PROJECT/blob/master/Phase2/Documentation/load_tweets.png)

![](https://github.com/htata31/PB_PROJECT/blob/master/Phase2/Visualizations/Query1.png)

![](https://github.com/htata31/PB_PROJECT/blob/master/Phase2/Visualizations/Query1_Vis1.png)
![](https://github.com/htata31/PB_PROJECT/blob/master/Phase2/Visualizations/query1_vis2.png)

![](https://github.com/htata31/PB_PROJECT/blob/master/Phase2/Visualizations/Query2.png)

![](https://github.com/htata31/PB_PROJECT/blob/master/Phase2/Visualizations/Query2_Vis.png)

![](https://github.com/htata31/PB_PROJECT/blob/master/Phase2/Visualizations/Query3.png)

![](https://github.com/htata31/PB_PROJECT/blob/master/Phase2/Visualizations/Query3_Vis.png)

![](https://github.com/htata31/PB_PROJECT/blob/master/Phase2/Visualizations/Query4.png)
![](https://github.com/htata31/PB_PROJECT/blob/master/Phase2/Visualizations/Query4_2.png)

![](https://github.com/htata31/PB_PROJECT/blob/master/Phase2/Visualizations/Query4_Vis.png)

![](https://github.com/htata31/PB_PROJECT/blob/master/Phase2/Visualizations/Query5.png)

![](https://github.com/htata31/PB_PROJECT/blob/master/Phase2/Visualizations/Query5_Vis.png)

![](https://github.com/htata31/PB_PROJECT/blob/master/Phase2/Visualizations/Query6.png)

![](https://github.com/htata31/PB_PROJECT/blob/master/Phase2/Visualizations/Query6_Vis.png)

![](https://github.com/htata31/PB_PROJECT/blob/master/Phase2/Visualizations/Query7.png)

![](https://github.com/htata31/PB_PROJECT/blob/master/Phase2/Visualizations/Query7_Vis.png)

![](https://github.com/htata31/PB_PROJECT/blob/master/Phase2/Visualizations/Query8.png)

![](https://github.com/htata31/PB_PROJECT/blob/master/Phase2/Visualizations/Query8_vis.png)

![](https://github.com/htata31/PB_PROJECT/blob/master/Phase2/Visualizations/Query9.png)

![](https://github.com/htata31/PB_PROJECT/blob/master/Phase2/Visualizations/Query9_Vis.png)

![](https://github.com/htata31/PB_PROJECT/blob/master/Phase2/Visualizations/Query10.png)

![](https://github.com/htata31/PB_PROJECT/blob/master/Phase2/Visualizations/Query10_Vis.png)

![](https://github.com/htata31/PB_PROJECT/blob/master/Phase2/Visualizations/Query11.png)

![](https://github.com/htata31/PB_PROJECT/blob/master/Phase2/Visualizations/Query11_Vis.png)

![](https://github.com/htata31/PB_PROJECT/blob/master/Phase2/Visualizations/Query12.png)

![](https://github.com/htata31/PB_PROJECT/blob/master/Phase2/Visualizations/Query12_Vis.png)

![](https://github.com/htata31/PB_PROJECT/blob/master/Phase2/Visualizations/Query13.png)

![](https://github.com/htata31/PB_PROJECT/blob/master/Phase2/Visualizations/Query14.png)

![](https://github.com/htata31/PB_PROJECT/blob/master/Phase2/Visualizations/Query14_Vis.png)

![](https://github.com/htata31/PB_PROJECT/blob/master/Phase2/Visualizations/Query15.png)

![](https://github.com/htata31/PB_PROJECT/blob/master/Phase2/Visualizations/Query15_Vis.png)




**4. Testing**

We have tested the result of the queries in jupyter – Spark environment and verified the results obtained with that of the Zeppelin results.

The below github link contain the visualizations for all the queries from jupyter
https://github.com/htata31/PB_PROJECT/tree/master/Phase2/Test


**5. Learning Outcome**

* Twitter streaming and handling huge data in Hadoop and spark
* Running queries to retrieve the data from Spark Data frames
* Data visualization to interpret the results using Apache – Zeppelin
* Explored other visualization tools – google charts, high charts

**6. Challenges**
*  Initial Zeppelin setup was tough
*  Not many tutorials to understand the hands-on use of Zeppelin

**7. References**
* https://www.coursera.org/learn/open-source-tools-for-data-science/lecture/gtChC/zeppelin-for-scala
*  https://scalegrid.io/blog/data-visualization-using-apache-zeppelin/
*  https://zeppelin.apache.org/docs/0.5.5-incubating/tutorial/tutorial.html
*  http://zeppelin.apache.org/docs/0.7.3/install/install.html#downloading-binary-package
*  https://www.youtube.com/watch?v=CfhYFqNyjGc
*  https://sourceforge.net/p/zeppelin/wiki/markdown_syntax/#section-1

Here is the GITHUB LINK
https://github.com/htata31/PB_PROJECT/tree/master/Phase2

Here is the link for tweets json file
https://github.com/htata31/PB_PROJECT/blob/master/Phase2/Source_Code/extractTweetsM.zip