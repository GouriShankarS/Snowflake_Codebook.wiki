/* Retain flags to track the pathway criteria */
    retain initial_consult_flag diagnostic_flag followup_flag non_frag_no_followup diagnostic_7days_flag;

    /* Initialize flags for each new pathway */
    if first.pathway_id then do;
        initial_consult_flag = 0;
        diagnostic_flag = 0;
        followup_flag = 0;
        non_frag_no_followup = 0;
        diagnostic_7days_flag = 0;
        first_event_date = event_start_date;
    end;

    /* Step 2.1: Check for INITIAL CONSULTATION or NON-SURGICAL THERAPIES */
    if subgroup in ('INITIAL CONSULTATION', 'NON-SURGICAL THERAPIES') then initial_consult_flag = 1;

    /* Step 2.2: Check for DIAGNOSTICS or RADIOLOGY AND IMAGING */
    if group in ('DIAGNOSTICS', 'RADIOLOGY AND IMAGING') then do;
        diagnostic_flag = 1;
        
        /* Step 2.3: Ensure there is no FOLLOW-UP CONSULTATION in the same pathway */
        if followup_flag = 0 then non_frag_no_followup = 1;

        /* Step 2.4: Check if INITIAL CONSULTATION or NON-SURGICAL THERAPIES appears within 7 days */
        if (event_start_date - first_event_date) <= 7 and 
           subgroup in ('INITIAL CONSULTATION', 'NON-SURGICAL THERAPIES') then diagnostic_7days_flag = 1;
    end;

 /* Step 2.5: Mark when a FOLLOW-UP CONSULTATION is found */
    if subgroup = 'FOLLOW-UP CONSULTATION' then followup_flag = 1;

    /* Final non-fragmented flag logic */
    if initial_consult_flag = 1 then non_frag_flag = 1;
    else if diagnostic_flag = 1 and followup_flag = 0 then non_frag_flag = 1;
    else if diagnostic_flag = 1 and diagnostic_7days_flag = 1 then non_frag_flag = 1;
    else if missing(event_end_date) then non_frag_flag = 1;
    else non_frag_flag = 0;

run;