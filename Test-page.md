/* Step 1: Sort the data by condition and pathway_start_date */
proc sort data=BHA_cfacts_plus;
    by condition pathway_start_date pathway_id;
run;

/* Step 2: Create a dataset to identify pathways with different conditions starting within 12 months */
data pathway_diff_condition;
    set BHA_cfacts_plus;
    by condition pathway_start_date;
    retain main_condition main_start_date main_pathway_id;

    /* Check if this is the first record for a new condition */
    if first.condition then do;
        main_condition = condition;
        main_start_date = pathway_start_date;
        main_pathway_id = pathway_id;
    end;

    /* Calculate the time difference in months */
    diff_months = intck('month', main_start_date, pathway_start_date);

    /* Check if the current pathway starts within 12 months and has a different condition */
    if diff_months > 0 and diff_months <= 12 and condition ne main_condition then do;
        flag_diff_condition = 1;
        output;
    end;

    /* Reset for new condition */
    if condition ne main_condition or last.condition then do;
        main_condition = condition;
        main_start_date = pathway_start_date;
        main_pathway_id = pathway_id;
    end;
run;

/* Step 3: Calculate the percentage of pathways with different conditions */
proc sql;
    /* Total number of unique pathways per condition */
    create table total_pathways as
    select condition as main_condition,
           count(distinct pathway_id) as total_pathways
    from BHA_cfacts_plus
    group by condition;

    /* Number of pathways with different conditions within 12 months */
    create table pathways_with_diff as
    select main_condition,
           count(distinct pathway_id) as diff_pathways,
           condition as secondary_condition
    from pathway_diff_condition
    where flag_diff_condition = 1
    group by main_condition, condition;

    /* Merge and calculate percentage */
    create table final_output as
    select a.main_condition,
           a.total_pathways,
           b.diff_pathways,
           b.secondary_condition,
           (b.diff_pathways / a.total_pathways) * 100 as percentage_diff
    from total_pathways as a
    left join pathways_with_diff as b
    on a.main_condition = b.main_condition;
quit;

/* Step 4: Print the final results */
proc print data=final_output;
    title "Percentage of Pathways with Different Conditions Within 12 Months";
    var main_condition total_pathways diff_pathways secondary_condition percentage_diff;
run;
