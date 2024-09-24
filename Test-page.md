/* Step 1: Sort dataset by member_id and event_start_date */
proc sort data=BHA_cfacts_plus out=claims_sorted;
    by member_id event_start_date;
run;

/* Step 2: Create a dataset with prior 9 months claims */
data prior_9_months;
    set claims_sorted;
    by member_id;
    
    /* Calculate 9-month prior date for comparison */
    prior_9_months_date = intnx('month', event_start_date, -9, 'same');
    
    /* Keep only relevant variables */
    keep claim_id member_id event_start_date prior_9_months_date;
run;

/* Step 3: Create a dataset with prior 12 months claims for the same condition */
data prior_12_months_same_condition;
    set claims_sorted;
    by member_id impairment_code;
    
    /* Calculate 12-month prior date for comparison */
    prior_12_months_date = intnx('month', event_start_date, -12, 'same');
    
    /* Keep only relevant variables */
    keep claim_id member_id impairment_code event_start_date prior_12_months_date;
run;

/* Step 4: Calculate overlap in prior 9 months */
proc sql;
    create table overlap_9_months as
    select distinct a.member_id, a.claim_id as current_claim, b.claim_id as prior_claim,
           a.event_start_date as current_date, b.event_start_date as prior_date,
           (a.event_start_date - b.event_start_date) as day_diff
    from claims_sorted a
    inner join prior_9_months b
    on a.member_id = b.member_id
    and b.event_start_date between b.prior_9_months_date and a.event_start_date
    where a.claim_id ne b.claim_id;
quit;

/* Step 5: Calculate overlap in prior 12 months for the same condition */
proc sql;
    create table overlap_12_months_condition as
    select distinct a.member_id, a.claim_id as current_claim, b.claim_id as prior_claim,
           a.event_start_date as current_date, b.event_start_date as prior_date,
           (a.event_start_date - b.event_start_date) as day_diff
    from claims_sorted a
    inner join prior_12_months_same_condition b
    on a.member_id = b.member_id
    and a.impairment_code = b.impairment_code
    and b.event_start_date between b.prior_12_months_date and a.event_start_date
    where a.claim_id ne b.claim_id;
quit;

/* Step 6: Calculate percentage overlap for both time windows */
proc sql;
    /* Total claims count */
    select count(distinct claim_id) into: total_claims from claims_sorted;
    
    /* Count of claims in overlap for prior 9 months */
    select count(distinct current_claim) into: overlap_9m_claims from overlap_9_months;
    
    /* Count of claims in overlap for same condition in prior 12 months */
    select count(distinct current_claim) into: overlap_12m_claims from overlap_12_months_condition;

    /* Calculate percentages */
    select 
        (calculated overlap_9m_claims / calculated total_claims) * 100 as overlap_9m_percentage,
        (calculated overlap_12m_claims / calculated total_claims) * 100 as overlap_12m_percentage
    from dual;
quit;

/* Step 7: Display final results */
proc print data=overlap_9_months; title 'Overlap in Prior 9 Months'; run;
proc print data=overlap_12_months_condition; title 'Overlap in Prior 12 Months for Same Condition'; run;
