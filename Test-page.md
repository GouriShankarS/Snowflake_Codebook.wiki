Test 1

data non_fragmented_flag;
    set BHA_cfacts_plus;
    by pathway_id event_start_date;

    retain first_group first_subgroup first_event_date;
    
    /* Identify first event with diagnostics or radiology and imaging group */
    if first.pathway_id then do;
        first_group = group;
        first_subgroup = subgroup;
        first_event_date = event_start_date;
    end;

    /* Apply logic to flag as non-fragmented */
    if first_group in ('DIAGNOSTICS', 'RADIOLOGY AND IMAGING') 
       and first_subgroup in ('INITIAL CONSULTATION', 'NON-SURGICAL THERAPIES')
       and (event_start_date - first_event_date <= 7)
       and subgroup ne 'FOLLOW-UP CONSULTATION' then do;
        pathway_type_new = 'Non-Fragmented';
    end;
    
    /* Propagate the flag to all records within the pathway */
    if not first.pathway_id then do;
        if lag(pathway_type_new) = 'Non-Fragmented' then pathway_type_new = 'Non-Fragmented';
    end;
run;


Test 2

data fragmented_flag;
    set BHA_cfacts_plus;
    by pathway_id event_start_date;

    retain first_subgroup;
    
    /* Identify first event with follow-up consultation */
    if first.pathway_id then do;
        first_subgroup = subgroup;
    end;

    /* Apply logic to flag as fragmented */
    if first_subgroup = 'FOLLOW-UP CONSULTATION' 
       and subgroup not in ('INITIAL CONSULTATION', 'NON-SURGICAL THERAPIES') then do;
        pathway_type_new = 'Fragmented';
    end;
    
    /* Propagate the flag to all records within the pathway */
    if not first.pathway_id then do;
        if lag(pathway_type_new) = 'Fragmented' then pathway_type_new = 'Fragmented';
    end;
run;


