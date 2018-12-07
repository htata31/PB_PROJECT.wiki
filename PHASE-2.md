
                                       CS5540 - Principles of Big Data Management

                                 A system to store, analyze, and visualize Twitter’s tweets

                                               Project Phase 2 Report

                                                  Team Details

                                               Harish Tata – hthnv

                                     Mastan Krishna Neeraj Padarthi – nmpkxr

                                              Saran Akkiraju – saf2k

Submitted contents
1. Phase 2 report
2. Apache Zeppelin Json file
3. SparkTweets.scala – Scala code file
4. Intellij Testing output files
5. Zeppelin query and visualization Screenshots


Goal
Design and implement ideas using Apache Spark
• To store the tweets in Spark SQL
• Write queries to explore and understand the data – at least 10 queries
• Develop interesting visualizations (e.g., pie chart, heat map, bar graphs)
Phase 2
1. Tweet collection:
• For phase 2, we have collected new set of tweets with key words related to “ipl”, “avengers”, “Syria”, “robotics” – in order to bring insights on the latest topics.
• Also performed word count on the new tweets
2. IntelliJ - SPARK:
• We have installed IntelliJ to simulate the SPARK environment in windows system. Then stored the collected tweet file into Spark localhost.
• We have used Scala version = 2.11.8 and then wrote the SQL queries to retrieve the results

**Code to load tweet file into spark**

**Result of word count**

**3. Apache – Zeppelin**
We have used Apache – Zeppelin to show the live demo of the SQL queries and also visualize the data in the real time

**Apache – Zeppelin Architecture**
![](https://github.com/htata31/PB_PROJECT/blob/master/Phase2/Documentation/Zeppelin_Architecture.PNG)

Ref : https://www.slideshare.net/KSLUG/kslug-zeppelin
Apache – Zeppelin Installation
Download the binary package with “all” interpreters and extract it in local.
Go to bin -> Zeppelin.cmd in windows command prompt, to start the Zeppelin server.
Once the server is started, goto http://localhost:8080 and click on the “Notebook” drop down and select -> create a new note
In the top section, We have added introduction and brief note using “%md” - the markdown interpreter to insert the text


In the second section, we load the data into Spark and run the queries to obtain the results. The below screenshot explains this.


Now as the data is loaded and RDD is created for this, we run the queries




**4. Testing**
We have tested the result of the queries in IntelliJ – Spark environment and verified the results obtained with that of the Zeppelin results.
The below folders contain the output CSV for the queries


**5. Learning Outcome**
• Twitter streaming and handling huge data in Hadoop and spark
• Running queries to retrieve the data from Spark Data frames
• Data visualization to interpret the results using Apache – Zeppelin
• Explored other visualization tools – google charts, high charts

**6. Challenges**
• Initial Zeppelin setup was tough
• Not many tutorials to understand the hands-on use of Zeppelin

**7. References**
• https://www.coursera.org/learn/open-source-tools-for-data-science/lecture/gtChC/zeppelin-for-scala
• https://scalegrid.io/blog/data-visualization-using-apache-zeppelin/
• https://zeppelin.apache.org/docs/0.5.5-incubating/tutorial/tutorial.html
• http://zeppelin.apache.org/docs/0.7.3/install/install.html#downloading-binary-package
• https://www.youtube.com/watch?v=CfhYFqNyjGc
• https://sourceforge.net/p/zeppelin/wiki/markdown_syntax/#section-1