##### Welcome to the Talend-DS wiki!

We are building a Talend job that scrapes and creates into a delimited text file. Users will be able to go to a website and scrape information off of it, as well as format the information in an easy to read format.

## 1. Project standards: MVP
Using the java library jsoup, we will scrape the web of a pharmacy company (CVS) throughout one state to
retrieve information about locations, store numbers, and phone number. This information
will be used for updating databases as needed. 
 
## 1.1  Feature 1: Talend Integration data output
Given the desired company (CVS) we plan to integrate the data scraping code with
talend open source studio as requested, and format the output as needed by the
company. This will ensure our data retrieved can be joined with the companies formatted
talend jobs.

## 1.2  Feature 2: All Locations
Using one pharmacy (CVS) we will scrape every state and gather all of the location information: Location, store numbers, and phone numbers. 

## 1.3 Feature 3: Stand alone client program
As feature 1 integrates Talend open studio, we will complete this program as a stand
alone application that integrates with talend but can be executed without opening talend
and running the job.

## Roles (Subject to change at companies discretion): 
Kim: GUI, Scraping code  
Nick: Scrapping, Talend job integration for code  
Stephanie: Scraping, Talend output integration with company  