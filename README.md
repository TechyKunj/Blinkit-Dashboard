![Screenshot (8)](https://github.com/user-attachments/assets/2bb44b34-c6cd-43e4-a70f-6bf70e2ab8bf)

# Blinkit Sales Analysis Dashboard

## Problem Statement  

- The Blinkit Sales Analysis project, developed in Power BI, delivers an **interactive dashboard** to assess sales performance across multiple dimensions.  
- It enables **data-driven decision-making** by visualizing KPIs, spotting patterns, and uncovering actionable insights from Blinkit’s sales dataset.  
- The dashboard equips stakeholders with a clear overview of sales activity, supporting **strategic planning and informed decisions**.  

---

## Steps Taken  

- **Step 1:** Import the CSV dataset into Power BI Desktop.  
- **Step 2:** In Power Query Editor, enable *column distribution*, *column quality*, and *column profile* for data validation.  
- **Step 3:** Clean and transform data to ensure accuracy.  
- **Step 4:** Define relevant KPIs as per business requirements.  
- **Step 5:** Build an interactive Power BI dashboard with slicers and visuals.  
- **Step 6:** Create a metrics table for dynamic interaction.  

### Example DAX Expression for Metrics 

Metrics = {
    ("Total Sales", NAMEOF('BlinkIT Grocery Data'[Total Sales]), 0),
    ("Avg Sales", NAMEOF('BlinkIT Grocery Data'[Avg Sales]), 1),
    ("Avg Rating", NAMEOF('BlinkIT Grocery Data'[Avg Rating]), 2),
    ("No of Items", NAMEOF('BlinkIT Grocery Data'[No of Items]), 3)
}
        
Snap of new calculated column ,

![Screenshot (1)](https://github.com/user-attachments/assets/dd2c856b-4126-4069-9ebc-050307838d4b)


        
- Step 7 : New measure was created to find total revenue.

Following DAX expression was written for the same,
        
        Total Sales = SUM('BlinkIT Grocery Data'[Sales])
        
A card visual was used to represent count of customers.

![Screenshot (4)](https://github.com/user-attachments/assets/0bb2aabd-58cb-4767-809f-b2424affcbe9)


        
 - Step 8 : New measure was created to find average sales,
 
 Following DAX expression was written for the same,
 
         Avg Sales = AVERAGE('BlinkIT Grocery Data'[Sales])
 
 A card visual was used to represent this value.
 

 
 ![Screenshot (5)](https://github.com/user-attachments/assets/88f0e04c-425d-43e8-8487-0e1381968fd3)


 
 - Step 9 : New measure was created to find out average rating per item.
 
 Following DAX expression was written to find total distance,
 
         Avg Rating = AVERAGE('BlinkIT Grocery Data'[Rating])
    
 A card visual was used to represent this average rating.
 
 
 ![Screenshot (6)](https://github.com/user-attachments/assets/914d9a12-daf3-4ae5-a2aa-cfd165ead577)
 
 - Step 10 : New measure was created to find out total number of items


         No of Items = COUNTROWS('BlinkIT Grocery Data')
 
 
![Screenshot (7)](https://github.com/user-attachments/assets/bf685955-01b1-4cbd-b04a-87e1ab114939)

# Snapshot of Dashboard (Power BI Service)

![Screenshot (8)](https://github.com/user-attachments/assets/2bb44b34-c6cd-43e4-a70f-6bf70e2ab8bf)

 


# Insights

A single page report was created on Power BI Desktop & it was then published to Power BI Service.

Following inferences can be drawn from the dashboard;

### [1] Total Number of Sales = $1.20M

   Highest number of Sales = Fruits & Vegetables ($178.12K)

   Lowest number of Sales = Seafoods ($9.08K)

   Highest number of Sales by outlet size = Medium size($507.9K)

   Lowset number of Sales by outlet size = High ($248.99K)


           
### [2] Average Ratings

    a) Meat - 4.0/5
    b) Fruits & Vegetables - 3.91/5
    c) Hpousehold - 3.95/5
    d) Health & Hygiene - 3.93/5
    e) Soft Drinks - 3.89/5
    f) Hard Drinks - 3.84/5
    g) Baking Goods - 3.95/5
    h) Frozen Foods - 3.93/5
    i) Dairy - 3.92/5
    j) Seafood - 3.91/5
    k) Starchy Foods - 3.91/5
    l) Breads - 3.83/5
    m) Breakfast - 3.90/5
    n) Snack Foods - 3.90/5
    o) Canned - 3.95/5
    p) Others - 3.93/5
  
  while calculating average rating, null values have been ignored as they were not relevant for some customers. 
  
  These ratings will change if different visual filters will be applied.  
  

 ### [3] Some other insights
 
 - Total 8523 items sold by different outlets at different location.​

- Items with Low fat content have the highest sales of 776.32K compared to regular fat i.e., 425.36K.​

- Data reveals that sales reached their peak in 2018, highlighting it as the highest-performing year in terms of revenue generation.​
 


 
