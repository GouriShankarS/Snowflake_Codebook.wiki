/* Step 1: Sort the dataset by pathway_id and event_start_date */
proc sort data=BHA_cfacts_plus;
    by pathway_id event_start_date;
run;

/* Step 2: Flag records based on Non-Fragmented Pathway criteria */
data BHA_cfacts_non_frag;
    set BHA_cfacts_plus;
    by pathway_id;

    /* Retain flags to track pathway logic */
    retain diagnostic_radiology_flag initial_consult_flag non_surgical_flag followup_flag non_frag_7days_flag;

    /* Reset flags for each new pathway */
    if first.pathway_id then do;
        diagnostic_radiology_flag = 0;
        initial_consult_flag = 0;
        non_surgical_flag = 0;
        followup_flag = 0;
        non_frag_7days_flag = 0;
        first_event_date = event_start_date;
    end;

    /* Step 2.1: Check if first event starts with Diagnostics or Radiology and Imaging */
    if first.pathway_id and group in ('DIAGNOSTICS', 'RADIOLOGY AND IMAGING') then diagnostic_radiology_flag = 1;

    /* Step 2.2: Check for Initial Consultation or Non-Surgical Therapies within 7 days of first event */
    if group in ('DIAGNOSTICS', 'RADIOLOGY AND IMAGING') and 
       (subgroup in ('INITIAL CONSULTATION', 'NON-SURGICAL THERAPIES')) and 
       (event_start_date - first_event_date) <= 7 then initial_consult_flag = 1;

    /* Step 2.3: Check for Follow-Up Consultation */
    if subgroup = 'FOLLOW-UP CONSULTATION' then followup_flag = 1;

    /* Step 2.4: Non-Fragmented condition (no follow-up consultation and initial consultation within 7 days) */
    if diagnostic_radiology_flag = 1 and initial_consult_flag = 1 and followup_flag = 0 then non_frag_7days_flag = 1;

    /* Final non-fragmented flag logic */
    if non_frag_7days_flag = 1 then non_frag_flag = 1;
    else non_frag_flag = 0;

run;

/* Step 3: Propagate the Non-Fragmented flag to all records in the same pathway */
proc sql;
    create table BHA_cfacts_non_frag_final as
    select a.*, 
           max(non_frag_flag) as final_non_frag_flag
    from BHA_cfacts_non_frag as a
    group by pathway_id
    order by pathway_id, event_start_date;
quit;

/* Step 4: Assign pathway type based on final flag */
data BHA_cfacts_final;
    set BHA_cfacts_non_frag_final;

    /* Final assignment of non-fragmented or other pathway */
    if final_non_frag_flag = 1 then pathway_type = 'Non-Fragmented';
    else pathway_type = 'Other';

    /* Drop temporary flag variables */
    drop diagnostic_radiology_flag initial_consult_flag non_surgical_flag followup_flag non_frag_7days_flag non_frag_flag first_event_date;
run;

/* Step 5: Validate original number of records is maintained */
proc sql;
    select count(*) as original_count from BHA_cfacts_plus;
    select count(*) as final_count from BHA_cfacts_final;
quit;

/* Step 6: Check the distribution of Non-Fragmented vs Other Pathways */
proc freq data=BHA_cfacts_final;
    tables pathway_type;
run;
