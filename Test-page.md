/* Step 1: Create a dataset with distinct pathways and their start dates */
proc sql;
   create table Pathways as
   select distinct pathway_id, 
          condition, 
          pathway_start_date
   from BHA_cfacts_plus;
quit;

/* Step 2: Identify pathways with another pathway starting within 12 months for a different condition */
proc sql;
   create table Pathways_Diff_Condition as
   select a.pathway_id as Primary_Pathway_ID,
          a.condition as Primary_Condition,
          a.pathway_start_date as Primary_Start_Date,
          b.pathway_id as Secondary_Pathway_ID,
          b.condition as Secondary_Condition,
          b.pathway_start_date as Secondary_Start_Date
   from Pathways a
   inner join Pathways b
   on a.pathway_id ne b.pathway_id and
      a.condition ne b.condition and
      b.pathway_start_date > a.pathway_start_date and
      b.pathway_start_date <= intnx('month', a.pathway_start_date, 12, 'same')
   order by a.condition, a.pathway_id, b.pathway_id;
quit;

/* Step 3: Calculate the number of primary pathways per condition */
proc sql;
   create table Total_Pathways as
   select condition as Primary_Condition, 
          count(distinct pathway_id) as Total_Pathways
   from Pathways
   group by condition;
quit;

/* Step 4: Calculate the percentage of pathways with a secondary condition starting within 12 months */
proc sql;
   create table Pathway_Percentages as
   select a.Primary_Condition,
          b.Secondary_Condition,
          count(distinct a.Primary_Pathway_ID) as Pathways_With_Secondary,
          c.Total_Pathways,
          calculated Pathways_With_Secondary / c.Total_Pathways * 100 as Percentage
   from Pathways_Diff_Condition a
   left join Pathways_Diff_Condition b
   on a.Primary_Condition = b.Primary_Condition
   left join Total_Pathways c
   on a.Primary_Condition = c.Primary_Condition
   group by a.Primary_Condition, b.Secondary_Condition, c.Total_Pathways;
quit;

/* Step 5: Display the final result */
proc print data=Pathway_Percentages;
   var Primary_Condition Secondary_Condition Pathways_With_Secondary Total_Pathways Percentage;
   title "Percentage of Pathways with Another Pathway Starting Within 12 Months for a Different Condition";
run;
