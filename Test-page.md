Test 1

 /* Step 1: Calculate the 9-12 month period for each pathway */
data pathway_claims_9_to_12;
    set BHA_cfacts_final;
    by pathway_id;

    /* Calculate the 9-12 month range from pathway start date */
    format nine_months_later twelve_months_later date9.;
    nine_months_later = intnx('month', pathway_start_date, 9, 'same');
    twelve_months_later = intnx('month', pathway_start_date, 12, 'same');
    
    /* Check if claim event falls between months 9 and 12 */
    if event_start_date >= nine_months_later and event_start_date <= twelve_months_later then claim_9_to_12 = 1;
    else claim_9_to_12 = 0;
run;

/* Step 2: Calculate percentage of pathways with claims between 9 and 12 months */
proc sql;
    create table condition_percentage_9_to_12 as
    select impairment_code, 
           count(distinct pathway_id) as total_pathways,
           sum(case when claim_9_to_12 = 1 then 1 else 0 end) as pathways_with_claim_9_to_12,
           (calculated pathways_with_claim_9_to_12 / calculated total_pathways) * 100 as percentage_9_to_12
    from pathway_claims_9_to_12
    group by impairment_code;
quit;

/* Step 3: View the results */
proc print data=condition_percentage_9_to_12;
    title "Percentage of Pathways with Claims Between Months 9 and 12";
run;

Test 2

/* Step 1: Create a dataset with the start date and condition for each pathway */
proc sql;
    create table pathway_start_dates as
    select distinct pathway_id, impairment_code, pathway_start_date
    from BHA_cfacts_final;
quit;

/* Step 2: Self-join to find pathways starting within 12 months for a different condition */
proc sql;
    create table different_condition_within_12 as
    select a.pathway_id as original_pathway_id, 
           a.impairment_code as original_condition, 
           b.pathway_id as secondary_pathway_id, 
           b.impairment_code as secondary_condition,
           b.pathway_start_date as secondary_start_date
    from pathway_start_dates a
    inner join pathway_start_dates b
    on a.member_id = b.member_id
    and a.pathway_id ne b.pathway_id /* Exclude the same pathway */
    and a.impairment_code ne b.impairment_code /* Must be a different condition */
    and b.pathway_start_date between a.pathway_start_date and intnx('month', a.pathway_start_date, 12, 'same');
quit;

/* Step 3: Calculate the percentage of pathways with another condition starting within 12 months */
proc sql;
    create table condition_percentage_different_within_12 as
    select original_condition, 
           count(distinct original_pathway_id) as total_pathways,
           count(distinct secondary_pathway_id) as pathways_with_different_condition,
           (calculated pathways_with_different_condition / calculated total_pathways) * 100 as percentage_with_different_condition,
           secondary_condition
    from different_condition_within_12
    group by original_condition, secondary_condition;
quit;

/* Step 4: View the results */
proc print data=condition_percentage_different_within_12;
    title "Percentage of Pathways with Another Condition Starting Within 12 Months";
run;


