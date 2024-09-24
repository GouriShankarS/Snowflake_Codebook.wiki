/* Step 1: Sort dataset by pathway_id, member_id, and event_start_date */
proc sort data=BHA_cfacts_plus out=claims_sorted;
    by pathway_id member_id event_start_date;
run;

/* Step 2: Create a dataset for prior 9 months claims within the same pathway */
data prior_9_months;
    set claims_sorted;
    by pathway_id member_id;
    
    /* Calculate 9-month prior date for comparison */
    prior_9_months_date = intnx('month', event_start_date, -9, 'same');
    
    /* Keep only relevant variables */
    keep claim_id pathway_id member_id impairment_code event_start_date prior_9_months_date;
run;

/* Step 3: Create a dataset for prior 12 months claims within the same pathway for the same condition */
data prior_12_months_same_condition;
    set claims_sorted;
    by pathway_id member_id impairment_code;
    
    /* Calculate 12-month prior date for comparison */
    prior_12_months_date = intnx('month', event_start_date, -12, 'same');
    
    /* Keep only relevant variables */
    keep claim_id pathway_id member_id impairment_code event_start_date prior_12_months_date;
run;

/* Step 4: Calculate overlap in prior 9 months per pathway_id */
proc sql;
    create table overlap_9_months as
    select a.pathway_id, a.member_id, a.claim_id as current_claim, b.claim_id as prior_claim,
           a.event_start_date as current_date, b.event_start_date as prior_date,
           (a.event_start_date - b.event_start_date) as day_diff
    from claims_sorted a
    inner join prior_9_months b
    on a.pathway_id = b.pathway_id
    and a.member_id = b.member_id
    and b.event_start_date between b.prior_9_months_date and a.event_start_date
    where a.claim_id ne b.claim_id;
quit;

/* Step 5: Calculate overlap in prior 12 months for the same condition within the same pathway */
proc sql;
    create table overlap_12_months_condition as
    select a.pathway_id, a.member_id, a.claim_id as current_claim, b.claim_id as prior_claim,
           a.event_start_date as current_date, b.event_start_date as prior_date,
           (a.event_start_date - b.event_start_date) as day_diff
    from claims_sorted a
    inner join prior_12_months_same_condition b
    on a.pathway_id = b.pathway_id
    and a.member_id = b.member_id
    and a.impairment_code = b.impairment_code
    and b.event_start_date between b.prior_12_months_date and a.event_start_date
    where a.claim_id ne b.claim_id;
quit;

/* Step 6: Calculate the percentage overlap per pathway_id */
proc sql;
    /* Calculate total claims per pathway_id */
    create table total_claims_per_pathway as
    select pathway_id, member_id, count(distinct claim_id) as total_claims
    from claims_sorted
    group by pathway_id, member_id;
    
    /* Calculate overlap count in prior 9 months per pathway_id */
    create table overlap_9m_per_pathway as
    select pathway_id, member_id, count(distinct current_claim) as overlap_9m_claims
    from overlap_9_months
    group by pathway_id, member_id;
    
    /* Calculate overlap count in prior 12 months for the same condition per pathway_id */
    create table overlap_12m_per_pathway as
    select pathway_id, member_id, count(distinct current_claim) as overlap_12m_claims
    from overlap_12_months_condition
    group by pathway_id, member_id;
quit;

/* Step 7: Merge the overlap results with total claims and calculate percentages */
proc sql;
    create table pathway_overlap_percentages as
    select a.pathway_id, a.member_id,
           a.total_claims,
           coalesce(b.overlap_9m_claims, 0) as overlap_9m_claims,
           coalesce(c.overlap_12m_claims, 0) as overlap_12m_claims,
           (calculated overlap_9m_claims / a.total_claims) * 100 as overlap_9m_percentage,
           (calculated overlap_12m_claims / a.total_claims) * 100 as overlap_12m_percentage
    from total_claims_per_pathway a
    left join overlap_9m_per_pathway b on a.pathway_id = b.pathway_id and a.member_id = b.member_id
    left join overlap_12m_per_pathway c on a.pathway_id = c.pathway_id and a.member_id = c.member_id;
quit;

/* Step 8: Merge the percentages back to the original dataset */
proc sql;
    create table BHA_cfacts_plus_with_pathway_overlap as
    select a.*, 
           b.overlap_9m_percentage, 
           b.overlap_12m_percentage
    from BHA_cfacts_plus a
    left join pathway_overlap_percentages b on a.pathway_id = b.pathway_id and a.member_id = b.member_id;
quit;

/* Step 9: View the final dataset with overlap percentages per pathway_id */
proc print data=BHA_cfacts_plus_with_pathway_overlap(obs=10); 
    var pathway_id member_id claim_id overlap_9m_percentage overlap_12m_percentage;
    title 'Sample of Dataset with Overlap Percentages per Pathway ID';
run;
