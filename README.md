# Data-Analysis-and-Forensic-Technology-Project-Using-Tableau-Excel-
This analysis highlights how to classify data and draw business conclusions from the forensic data given.

## Background Info of Task 1
Using a data unification algorithm, the tech team at our client, Daikibo, converted all telemetry data collected from its 4 factories:

•	Daikibo Factory Meiyo (Tokyo, Japan)

•	Daikibo Factory Seiko (Osaka, Japan)

•	Daikibo Berlin (Berlin, Germany)

•	Daikibo Shenzhen (Shenzhen, China)

Each location has 9 types of machines, sending a message every 10 mins. Daikibo had been collecting this data for one month (May 2021) and they shared this data in the form of a single JSON file.

The reason the client wanted to collect telemetry was to answer 2 questions:

1.	In which location did machines break the most?

2.	What are the machines that broke most often in that location?

## Task 1
My first task was to analyze the telemetry data collected by Daikibo in Tableau. 
I concluded that:

1.	The machines broke down most in their Daikibo Factory Seiko (Osaka, Japan) location. 

2.	The machines that broke most often in that location were the Laser Welder machines.

![Image](https://github.com/user-attachments/assets/2df17eae-2ee1-4735-a7a7-a37c5b361b52)

## Background Info of Task 2
After a worrisome number of internal complaints about gender inequality in terms of salary, Daikibo Industrials wanted us to help them investigate.

The Forensic Tech team built an algorithm to quantify “level of gender pay equality” for most job roles within the company, in all company locations. The Forensics lead thought it would be a great idea for me to finish the job.

## Task 2
We processed all data on employee compensation and generated an Excel file containing 4 columns:

1.	Factory
2.	Job Role
3.	Equality Score (integer; ranging between -100 and +100; 0 is ideal)
4.	Equality class, classifying the equality score into 3 types:
   
   Fair (+-10)
   
   Unfair (<-10 AND >10)
   
   Highly Discriminative (<-20 AND >20)
   
Examples:

•	10 → Fair

•	-9 → Unfair

•	-30 → Highly Discriminative

![Image](https://github.com/user-attachments/assets/7a4d6d2a-5440-42e6-848c-1ac6accae6ef)

