# Power BI Assignment

## Project Overview

This project is a Power BI assessment for JCars Logistics Company. It uses the provided flat sales and logistics dataset, stores it in an Aiven PostgreSQL database, and connects Power BI to that database to build an interactive dashboard for business analysis.

The goal of the assignment is to show how to:

- Import the JCars Logistics dataset into Aiven PostgreSQL
![Importing the dataset into Aiven PostgreSQL](Pictures/Screenshot%20from%202026-07-06%2020-17-04.png)
![Confirming the dataset import in PostgreSQL](Pictures/Screenshot%20from%202026-07-06%2020-24-55.png)
- Configure the database connection securely
![Configuring the database connection](Pictures/Screenshot%20from%202026-07-06%2020-29-41.png)
![Power BI connection setup](Pictures/Screenshot%20from%202026-07-06%2020-31-05.png)
![Power BI connection details](Pictures/Screenshot%20from%202026-07-06%2021-24-59.png)
![Power BI certificate setup](Pictures/Screenshot%20from%202026-07-06%2021-28-04.png)
![Power BI encrypted connection](Pictures/Screenshot%20from%202026-07-06%2021-28-39.png)
![Power Query transformation step](Pictures/Screenshot%20from%202026-07-06%2021-31-20.png)
![Power BI model view](Pictures/Screenshot%20from%202026-07-06%2021-32-22.png)
![Final report view](Pictures/Screenshot%20from%202026-07-06%2021-32-46.png)
- Add and use the SSL certificate
![Aiven certificate download](Pictures/https___dev-to-uploads.s3.us-east-2.amazonaws.com_uploads_articles_5qgk12gn54ahvxy7gipq.webp)
![Aiven SSL certificate import](Pictures/https___dev-to-uploads.s3.us-east-2.amazonaws.com_uploads_articles_dt4ih1outthg9v3ojiip.webp)
![Trusted root certificate configuration](Pictures/https___dev-to-uploads.s3.us-east-2.amazonaws.com_uploads_articles_0uwaaoc3erfl05xonnft.webp)
![Power BI encrypted cloud connection](Pictures/https___dev-to-uploads.s3.us-east-2.amazonaws.com_uploads_articles_39vxkujpy3mr1yke81gc.webp)
![Power BI PostgreSQL host settings](Pictures/https___dev-to-uploads.s3.us-east-2.amazonaws.com_uploads_articles_sba8uvuzf2rpromzgn9y.webp)
![Power BI credentials screen](Pictures/https___dev-to-uploads.s3.us-east-2.amazonaws.com_uploads_articles_4j6ybghc9kkrjul9v8r7.webp)
![Power BI report connection test](Pictures/https___dev-to-uploads.s3.us-east-2.amazonaws.com_uploads_articles_0lwgmhdesq8hgcxb0b04.webp)
![Power BI secure database workflow](Pictures/https___dev-to-uploads.s3.us-east-2.amazonaws.com_uploads_articles_gzu9e1wwsd1u5zuksg79.webp)
- Connect Power BI to a cloud-hosted PostgreSQL database
- Clean and prepare the data for reporting
- Build calculations, visuals, and insights for management decision-making

## Assignment Scope

JCars Logistics imports, sells, and delivers cars to customers across different regions in Kenya. The raw table contains sales and logistics records that must be transformed into a useful analytical model in Power BI.

The final dashboard should answer questions about:

- Total cars sold
- Total revenue and gross profit
- Best-performing car makes, models, vehicle types, branches, and regions
- Sales representatives, customer types, payment methods, and delivery performance
- Monthly trends, logistics cost, discounts, ratings, and returns or cancellations

## Workflow

### 1. Import the dataset into Aiven PostgreSQL

Load the provided JCars Logistics dataset into your Aiven PostgreSQL database. Make sure the table is imported correctly and that the column names and data types are verified after upload.

### 2. Configure the database connection

Set up the PostgreSQL connection details in Aiven and confirm that the database is reachable from your local environment.

### 3. Add and use the SSL certificate

Download the SSL certificate from Aiven and configure it for secure communication between Power BI and the PostgreSQL database.

### 4. Connect Power BI to Aiven PostgreSQL

Use the PostgreSQL connector in Power BI Desktop to connect to the Aiven database, authenticate successfully, and load the required table for analysis.

### 5. Prepare and clean the data

Clean the dataset so that it supports reliable reporting. Typical preparation tasks include:

- Checking for missing or duplicate values
- Verifying date, numeric, and text data types
- Standardizing values for region, branch, vehicle type, payment status, and similar fields
- Creating a date table if needed for time-based analysis

### 6. Build calculations and measures

Create the DAX measures needed to answer the dashboard questions. These may include:

- Total revenue
- Total units sold
- Total orders
- Gross profit
- Gross profit margin
- Average delivery days
- Average customer rating
- Revenue by make, model, region, branch, and payment method

### 7. Design the dashboard

Create a clean, interactive Power BI report with KPI cards, slicers, charts, ranking visuals, and summary insights.

## Required Dashboard Questions

The dashboard should answer the following business questions:

1. What is the total number of cars sold?
2. What is the total sales revenue recorded by the company?
3. What is the total gross profit and gross profit margin?
4. Which car make generated the highest sales revenue?
5. Which car model had the highest number of units sold?
6. Which vehicle type performed best by revenue and by units sold?
7. Which branch generated the highest revenue?
8. Which region or county had the strongest sales performance?
9. Which sales representative generated the highest revenue and the highest units sold?
10. Which lead source or sales channel produced the most valuable customers?
11. What is the monthly trend of revenue, units sold, and gross profit?
12. Which payment method contributed the most to total revenue?
13. What is the payment status breakdown by revenue and number of orders?
14. Which delivery status has the highest number of orders?
15. What is the average delivery time in days by region, branch, and car make?
16. Which branch has the highest logistics cost compared to sales revenue?
17. Which car make or model gives the best profit margin?
18. Which customer type contributes the highest revenue?
19. What is the relationship between discount and sales revenue?
20. What is the relationship between customer rating and revenue or units sold?
21. Which orders or customers should management investigate further based on the dashboard?
22. Who are the top 10 customers by sales revenue?
23. Which cars are most frequently returned or cancelled?
24. What are the best-performing cars by year of manufacture?
25. What business recommendations would you give JCars Logistics based on your findings?

## Minimum Dashboard Requirements

Your Power BI report should include:

- KPI cards for revenue, units sold, number of orders, gross profit, average delivery days, and average rating
- At least one trend chart
- At least one map or regional performance visual
- At least one ranking visual for car make or model performance
- At least one visual comparing revenue, costs, and profit
- Slicers for date or month, region, branch, car make, vehicle type, and payment status
- A short insights section or summary page

## Dashboard Summary

The `Luxdev_Assignment.pbix` report contains 6 pages. The main dashboard page brings together the key business metrics and supporting visuals:

- KPI cards for total cars sold, total revenue, gross profit, logistics cost, average delivery days, average rating, and number of customers
- Monthly revenue trend line charts
- A line chart comparing monthly revenue and gross profit
- A column chart showing average customer rating by car make
- A treemap showing revenue by region
- A text title banner for the dashboard heading

The report structure suggests the main focus is on performance tracking, customer satisfaction, and regional revenue distribution. The visible visuals support quick comparison of sales, profitability, delivery performance, and car make ratings.

## Dashboard Presentation

The dashboard presentation follows a simple story across the report pages:

1. Page 1 presents the main KPI cards for cars sold, revenue, gross profit, logistics cost, delivery days, customer rating, and customer count.
![Page 1 — KPI overview](Pictures/Screenshot%20from%202026-07-07%2009-52-06.png)
2. Page 2 shows the monthly revenue trend so performance can be tracked over time.
![Page 2 — Monthly revenue trend](Pictures/Screenshot%20from%202026-07-07%2009-54-55.png)
3. Page 3 compares average customer rating by car make using a column chart.
![Page 3 — Rating by car make](Pictures/Screenshot%20from%202026-07-07%2009-56-08.png)
4. Page 4 compares monthly revenue and gross profit on a shared line chart.
![Page 4 — Revenue vs Gross Profit](Pictures/Screenshot%20from%202026-07-07%2009-57-52.png)
5. Page 5 acts as the main landing page with the title banner, KPI cards, trend visuals, and the treemap for revenue by region.
![Page 5 — Landing page and treemap](Pictures/images/image.png)
This layout makes the report easy to read from top-level business performance down to supporting detail, with emphasis on revenue, profitability, customer feedback, and regional performance.

## Related Article Reference

### A Step-by-Step Tutorial on Power BI’s Local and Cloud Connections

This README aligns with the article content for Power BI connections to PostgreSQL databases. The article explains:

- How to connect Power BI to a local PostgreSQL database
- How to connect Power BI to a cloud-based PostgreSQL database such as Aiven
- How to use DBeaver to test and manage the local PostgreSQL connection
- How to download and import the Aiven SSL certificate
- How to enable encrypted connection settings in Power BI for the cloud database

### Local PostgreSQL Connection Summary

- Install PostgreSQL locally and set up the database
- Use DBeaver to confirm the connection
- Open Power BI Desktop and choose PostgreSQL database from Get Data
- Enter the host, port, database name, username, and password
- Leave encrypted connection unchecked for local use
- Load the table into Power BI for analysis

### Cloud PostgreSQL Connection Summary

- Create an Aiven PostgreSQL instance
- Download the CA certificate from Aiven
- Import the certificate into Trusted Root Certification Authorities
- Return to Power BI and connect to the Aiven database
- Enter the Aiven host, port, database name, username, and password
- Enable encrypted connection for the cloud database
- Load the data into Power BI for reporting


