/* Step 1: Calculate percentage of pathways with a claim between months 9 and 12 in the same condition */

/* Calculate the time difference between event date and pathway start date */
data pathways_time_diff;
    set BHA_cfacts_final;
    
    /* Calculate the difference in months between event start date and pathway start date */
    months_diff = intck('month', pathway_start_date, event_start_date);

    /* Flag records where the time difference is between 9 and 12 months */
    if 9 <= months_diff <= 12 then in_9_12_months = 1;
    else in_9_12_months = 0;
run;

/* Summarize for each pathway and condition */
proc sql;
    create table pathways_9_12_summary as
    select condition, pathway_id,
           max(in_9_12_months) as has_claim_in_9_12 /* If any claim is in 9-12 month window, flag the pathway */
    from pathways_time_diff
    group by condition, pathway_id;
quit;

/* Calculate the percentage of pathways with a claim between months 9 and 12 per condition */
proc sql;
    create table condition_9_12_percentage as
    select condition,
           sum(has_claim_in_9_12) / count(*) * 100 as pct_claims_in_9_12
    from pathways_9_12_summary
    group by condition;
quit;


/* Step 2: Calculate percentage of pathways with another pathway starting within 12 months for a different condition */

/* First, join the dataset with itself to compare different pathways for different conditions */
proc sql;
    create table pathways_joined as
    select a.pathway_id as pathway_id_a, a.condition as condition_a, a.pathway_start_date as start_a,
           b.pathway_id as pathway_id_b, b.condition as condition_b, b.pathway_start_date as start_b
    from BHA_cfacts_final as a, BHA_cfacts_final as b
    where a.member_id = b.member_id
      and a.pathway_id ne b.pathway_id
      and a.condition ne b.condition
      and intck('month', a.pathway_start_date, b.pathway_start_date) <= 12; /* Check if the second pathway starts within 12 months */
quit;

/* Now summarize to get the percentage of pathways with another pathway for a different condition */
proc sql;
    create table pathways_secondary_condition as
    select condition_a as primary_condition, condition_b as secondary_condition,
           count(distinct pathway_id_a) as primary_pathways_with_secondary,
           count(distinct pathway_id_a) / (select count(distinct pathway_id) 
                                           from BHA_cfacts_final where condition = condition_a) * 100 
           as pct_with_secondary_condition
    from pathways_joined
    group by condition_a, condition_b;
quit;