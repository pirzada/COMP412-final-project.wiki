# Project Documentation:

This project has used K-means clustering on dataset for our results. The K-means clustering was used in Rapidminer Studio. The details are as follows:


# Clustering

"Cluster analysis or clustering is the task of grouping a set of objects in such a way that objects in the same group (called a cluster) are more similar (in some sense or another) to each other than to those in other groups (clusters)." [1]

## Clustering Algorithms:

There are various clustering algorithms. Though, K-means is the most popular algorithm for clustering.


# K-means Clustering:

"K-means clustering aims to partition n observations into k clusters in which each observation belongs to the cluster with the nearest mean, serving as a prototype of the cluster. This results in a partitioning of the data space into Voronoi cells.k-means clustering aims to partition n observations into k clusters in which each observation belongs to the cluster with the nearest mean, serving as a prototype of the cluster. This results in a partitioning of the data space into Voronoi cells." [2]

## Synopsis

"This operator performs clustering using the k-means algorithm. Clustering is concerned with grouping objects together that are similar to each other and dissimilar to the objects belonging to other clusters. Clustering is a technique for extracting information from unlabelled data. k-means clustering is an exclusive clustering algorithm i.e. each object is assigned to precisely one of a set of clusters." [2b]

## Description

"This operator performs clustering using the k-means algorithm. k-means clustering is an exclusive clustering algorithm i.e. each object is assigned to precisely one of a set of clusters. Objects in one cluster are similar to each other. The similarity between objects is based on a measure of the distance between them.

Clustering is concerned with grouping together objects that are similar to each other and dissimilar to the objects belonging to other clusters. Clustering is a technique for extracting information from unlabeled data. Clustering can be very useful in many different scenarios e.g. in a marketing application we may be interested in finding clusters of customers with similar buying behavior.

Here is a simple explanation of how the k-means algorithm works. First of all we need to introduce the notion of the center of a cluster, generally called its centroid. Assuming that we are using Euclidean distance or something similar as a measure we can define the centroid of a cluster to be the point for which each attribute value is the average of the values of the corresponding attribute for all the points in the cluster. The centroid of a cluster will sometimes be one of the points in the cluster, but frequently it will be an imaginary point, not part of the cluster itself, which we can take as marking its center.

For this method of clustering we start by deciding how many clusters we would like to form from our data. We call this value k. The value of k is generally a small integer, such as 2, 3, 4 or 5, but may be larger.

We next select k points. These are treated as the centroids of k clusters, or to be more precise as the centroids of k potential clusters, which at present have no members. We can select these points in any way we wish, but the method may work better if we pick k initial points that are fairly far apart.We now assign each of the points one by one to the cluster which has the nearest centroid. When all the objects have been assigned we will have k clusters based on the original k centroids but the centroids will no longer be the true centroids of the clusters. Next we recalculate the centroids of the clusters, and then repeat the previous steps, assigning each object to the cluster with the nearest centroid etc. The entire algorithm can be summarized as

Choose a value of k. Select k objects in an arbitrary fashion. Use these as the initial set of k centroids. Assign each of the objects to the cluster for which it is nearest to the centroid. Recalculate the centroids of the k clusters. Repeat steps 3 and 4 until the centroids no longer move." [2b]


# Rapidminer:

"RapidMiner, the open source predictive analytics platform, is disrupting the market by empowering enterprises to include predictive analytics in any business process—closing the loop between insight and action. RapidMiner’s effortless solution makes predictive analytics lightning-fast for today’s modern analysts, radically reducing the time to unearth opportunities and risks. RapidMiner delivers game-changing expertise from the largest worldwide predictive analytics community." [3]

## Working in Rapidminer

"RapidMiner Studio requires a license for operation. When you open it for the first time, a login screen prompts for your rapidminer.com login credentials. Once logged in, if you have purchased a license, the system installs it based on those credentials. If you have not purchased a license, the system installs a 14-day trial of RapidMiner Studio Professional." [4]

# Spring Framework

Spring is a web based java framework. It is open source and distributed for free under Apache License 2.0. It is very popular for its lightweight nature and its Inversion of Control feature. Spring uses MVC architecture and is ideal for web and rest based applications. It is very flexible and provide various way to write your code like using xml based configuration or annotation base or pure java base. It also support aspect oriented programming and various Object Relational model.

## Working in Spring environment

Eclipse provides many plugins to directly setup the spring project. Either one can use the environment provided by eclipse or install spring jars and embed those in the project. Like any other web application it also require a server to host the application and some logger dependencies. 

# Other Open Source software 

Apache tomcat Server 7.0<br>
Eclipse<br>
Junit<br>
Github

# File information

The following are the important folder and files information of our project.

## LocusCourseSearch folder

Locus Course Search folder contains the java web bases project and UI pages and it's resources. We used java for easy search on the clustered results. Folder also include test class based on junit test framework to test the methods of our application.

## Reading Schedule.rmp

It is a rapidminer file for reading schedule and preparing new datasets.

## Reading Schedule.properties

It is also a rapidminer file in support of the above file.

## schedule-fit.properties

It is a rapidminer's repository file.

## Schedule of Classes for Fall 2015.xls

It is our raw material in Excel file. It is our dataset file contains all the basic information of Loyola courses and its related information including class timings, dates and campus locations etc.

## cluster_results.csv file

It is a comma separated file which contains clustered data and our result.

#Project Setup Details

Download the project and import it into eclipse.<br>
Resolve all the dependencies and check for class path.<br>
Setup tomcat server and set it as your application server.<br>
Change the path of files used inside the project according to your local path.<br>
Run the server and test it in any browser.<br>

##How to Test

Enter URL http://localhost:8080/LocusCourseSearch/search.htm in browser.<br>
Select the desired class, department and term.<br>
The next page shows the clustered result and the frequency.<br>
Clicking on the cluster id the expanded result can be seen for particular classes.<br>

# Our Team

We have three team members:
* Hattan Baraqn
* Richa Seth
* Muhammad Pirzada


# Roles

All of us has different roles in this project.

**Hattan:** He was responsible for clustering algorithm and building the project processes in Rapidminer.

**Richa:** She worked on java based web application and UI pages.

**Muhammad:** He was working on datasets, rapidminer and project documentation.


# Contact Us

In case, you want to contact with the team members, you are welcome to do so. Here are the email IDs of our team.

hbaraqan@luc.edu

rseth@luc.edu

mpirzada@luc.edu


# References:
[1] https://en.wikipedia.org/wiki/Cluster_analysis 

[2] https://en.wikipedia.org/wiki/K-means_clustering 

[2b] http://docs.rapidminer.com/studio/operators/modeling/clustering/k_means.html 

[3] https://rapidminer.com/us/ 

[4] http://docs.rapidminer.com/studio/installation/ 