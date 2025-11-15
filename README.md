# Lead-to-Delivery Funnel Analysis & Dashboarding

### Dashboard Link : https://1drv.ms/x/c/a8b816a765706756/EQi7zxJkzP5Dm0x0YdYPaA0BJuaQSLcimkwD2c3jKTVUwA?e=5veHES

## Problem Statement

This dashboard helps the business understand its **lead-to-delivery funnel** more effectively. It highlights how well different types of leads (hot, warm, cold) are converting into successful deliveries and where bottlenecks such as delays, cancellations, and poor follow-ups are occurring.

Using this dashboard, stakeholders can clearly see that while the **overall conversion rate is ~81%**, **warm leads are underperforming** even though they form the **majority (~50%) of all leads**. It also shows that there are **significant TAT (Turnaround Time) delays** in both the pre-booking process and the final order delivery stage.

The dashboard further reveals that **27% of cancellations** primarily occur due to **price-related issues, lack of attractive financing options, and model unavailability**.  

From a customer experience standpoint, the **average NPS is 7.8**, and most customers rate their experience **between 6–8 out of 10**, indicating **moderate satisfaction but limited delight**. This means a large portion of customers are either **neutral or detractors**, and the business must work on improving its service experience and communication to turn them into promoters.

By identifying these gaps—underperforming warm leads, delays in TAT, high cancellation reasons, and average satisfaction—the company can redesign processes, strengthen follow-ups, improve pricing & financing communication, and introduce digital tracking and SLAs to reduce delays (potentially by **around 20%**).

### Steps followed 

- Step 1 : Load data into Excel, dataset is a csv file.
- Step 2 : Open power query editor & in view tab under Data preview section, check "column distribution", "column quality" & "column profile" options.
- Step 3 : Also since by default, profile will be opened only for 1000 rows so you need to select "column profiling based on entire dataset".
- Step 4 : It was observed that in some columns errors & empty values were present (for example, timestamps related to booking or delivery events).
- Step 5 : For calculating key KPIs like average TAT or NPS, null values were not taken into account when they represented missing or non-applicable data and formed a very small percentage of total rows. 
- Step 6 : In the report view, under the view tab, theme was selected.
- Step 7 : Since the data contains various ratings (overall rating, NPS-related scores, etc.), a new visual was added using the three ellipses in the visualizations pane in report view to better represent these scores.
- Step 8 : Visual filters (Slicers) were added for fields like "Lead Type" (Hot/Warm/Cold), "Stage", "Source of Lead" & "Region".
- Step 9 : Two card visuals were added to the canvas, one representing overall **conversion rate** & the other representing **overall cancellation rate**.
           Using visual level filter from the filters pane, basic filtering was used & null values were unselected for consideration into average/calculation.
           
           Although, by default, while calculating average, blank values are ignored.
- Step 10 : A bar chart was also added to the report design area representing the number of leads by type (Hot, Warm, Cold) and their respective outcomes (Converted / Not Converted). While creating this visual, field named "Lead Type" was added to the Legends bucket, thus number of leads are also segregated according to their category. 
- Step 11 : Ratings Visual was used to represent different customer experience metrics, such as,

  (a) Overall Experience Rating

  (b) Pre-booking Experience
  
  (c) Booking & Financing Clarity
  
  (d) Delivery Experience
  
  (e) Post-delivery Follow-up
  
  (f) Likelihood to Recommend (NPS-related)

In the dataset, some rating parameters may be assigned value 0, representing "not applicable" for some customers.

All these values have been ignored while calculating average rating for each of the parameters mentioned above.

- Step 12 : In the report view, under the insert tab, two text boxes were added to the canvas, in one of them the name of the company/product was mentioned & in the other one the company's tagline was written.
- Step 13 : In the report view, under the insert tab, using shapes option from elements group a rectangle was inserted & similarly using image option company's logo was added to the report design area. 
- Step 14 : Calculated column was created in which leads/customers were grouped (for example, into score bands or journey stages) to help segment analysis.

for creating new column following DAX expression was written (example for grouping NPS scores);
       
        NPS Group = 
        
        IF(Leads[NPS] <= 6, "Detractors (0-6)",
        
        IF(Leads[NPS] <= 8, "Passives (7-8)",
        
        "Promoters (9-10)"))
        
Snap of new calculated column ,

![Snap_1](https://github.com/user-attachments/assets/f83ec3b2-f2f2-4e3a-890a-18fbaec91a3f)

        
- Step 15 : New measure was created to find total count of leads.

Following DAX expression was written for the same,
        
        Count of Leads = COUNT(Leads[Lead ID])
        
A card visual was used to represent count of leads.

![Snap_Count](https://github.com/user-attachments/assets/042948b8-233e-451b-a95b-64bac80c4843)

        
 - Step 16 : New measure was created to find **conversion %**,
 
 Following DAX expression was written to find % of converted leads,
 
         Conversion % = 
            DIVIDE(Leads[Count of Converted Leads], Leads[Count of Leads]) * 100
 
 A card visual was used to represent this percentage.
 
 Snap of % of converted hot/warm/cold leads (after applying respective slicers)
 
 ![Snap_Percentage](https://github.com/user-attachments/assets/722c2871-2217-46e7-b10a-f8743b698462)

 
 - Step 17 : New measure was created to calculate **average TAT** (Turnaround Time) for key stages & a card visual was used to represent those averages.
 
 Following DAX expression was written to find average TAT (example),
 
         Avg TAT (Pre-Booking) = AVERAGE(Leads[PreBooking_TAT])
    
 A card visual was used to represent this TAT along with similar cards for delivery TAT.
 
 
 ![Snap_3](https://github.com/user-attachments/assets/7a8411e5-bd3e-4f10-a4d4-c53f88e48734)
 
 - Step 18 : The report was then published to Power BI Service.
 
 


# Snapshot of Dashboard (EXCEL Dashboard)

![dashboard_snapo](https://github.com/user-attachments/assets/a85b143a-5991-49f0-a903-d5ad5db30117)

 

# Insights

A single page report was created on Power BI Desktop & it was then published to Power BI Service.

Following inferences can be drawn from the dashboard;

### [1] Funnel & Conversion Overview

   Overall Conversion Rate ≈ **81%**

   Hot Leads – convert at the **highest rate (~70%)**

   Warm Leads – make up the **majority (~50%) of total leads** but are **underperforming in sales**

   Cold Leads – **rarely convert** and contribute very little to final deliveries

           thus, while overall conversion is strong, the **biggest opportunity lies in improving warm lead performance**.
           
### [2] Customer Satisfaction & NPS

   - **Average NPS = 7.8**, indicating many customers are **neutral or detractors**.
   - Most customers rated their experience **between 6–8 out of 10**, showing **moderate satisfaction but limited delight**.

  while calculating average rating, null or non-applicable values have been ignored. 
  
  These ratings will change if different visual filters (e.g., by lead type, region, or source) are applied.  
  
### [3] Delays & TAT (Turnaround Time)

   There are **significant TAT delays**:

   a) During the **pre-booking process**  
   b) In **order delivery timelines**  

   Introducing a **digital tracker** along with **Service-Level Agreements (SLAs)** can help **reduce delays by approximately 20%**.

   Average TAT values & their impact can be sliced further by stage, region, lead type, etc., in the dashboard.

 ### [4] Some other insights
 
 ### Lead Types & Performance
 
 1.1) Warm leads constitute around **50%** of the leads but **lag in conversion** compared to hot leads.
 
 1.2) Hot leads, although fewer in volume, have the **highest conversion rate (~70%)**.
 
 1.3) Cold leads **rarely convert**, indicating limited ROI if handled the same way as hot/warm leads.
 
         thus, **prioritizing structured follow-ups and better nurturing for warm leads** can significantly improve overall performance.
 
 ### Cancellations
 
 2.1) **27% of cancellations** are primarily due to **pricing issues**.
 
 2.2) A significant portion of cancellations occurs due to **financing option limitations or lack of clarity**.
 
 2.3) Remaining cancellations are largely driven by **model unavailability**.
 
         thus, better **pricing communication, flexible financing options, and improved inventory visibility** are critical.
         
### Customer Experience & Communication

3.1) Limited **after-delivery communication** reduces opportunities for referrals and repeat purchases.

3.2) Customers often face **pricing and financing clarity issues**, which impacts their overall satisfaction and likelihood to recommend.
       
       thus, a **clearer communication journey** (pre-booking → booking → delivery → post-delivery) can boost NPS and ratings.

### Process & Follow-Ups

4.1) **Inconsistent follow-ups** on warm leads result in lost opportunities.

4.2) **Manual coordination** between teams leads to delays and errors in the funnel.

4.3) **Training staff** and introducing **rewards/incentives** can enhance **retention and conversion rates by 10–12%**.

        thus, automating workflows, tracking SLAs, and incentivizing teams can substantially improve funnel efficiency and customer satisfaction.
