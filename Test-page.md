/* Step 6: Calculate the percentage overlap per member_id */
proc sql;
    /* Calculate total claims per member_id */
    create table total_claims_per_member as
    select member_id, count(distinct claim_id) as total_claims
    from claims_sorted
    group by member_id;
    
    /* Calculate overlap count in prior 9 months per member_id */
    create table overlap_9m_per_member as
    select member_id, count(distinct current_claim) as overlap_9m_claims
    from overlap_9_months
    group by member_id;
    
    /* Calculate overlap count in prior 12 months for the same condition per member_id */
    create table overlap_12m_per_member as
    select member_id, count(distinct current_claim) as overlap_12m_claims
    from overlap_12_months_condition
    group by member_id;
quit;

/* Step 7: Merge the overlap results with total claims and calculate percentages */
proc sql;
    create table member_overlap_percentages as
    select a.member_id,
           a.total_claims,
           coalesce(b.overlap_9m_claims, 0) as overlap_9m_claims,
           coalesce(c.overlap_12m_claims, 0) as overlap_12m_claims,
           (calculated overlap_9m_claims / a.total_claims) * 100 as overlap_9m_percentage,
           (calculated overlap_12m_claims / a.total_claims) * 100 as overlap_12m_percentage
    from total_claims_per_member a
    left join overlap_9m_per_member b on a.member_id = b.member_id
    left join overlap_12m_per_member c on a.member_id = c.member_id;
quit;

/* Step 8: Merge the percentages back to the original dataset */
proc sql;
    create table mains_with_overlap as
    select a.*, 
           b.overlap_9m_percentage, 
           b.overlap_12m_percentage
    from main a
    left join member_overlap_percentages b on a.member_id = b.member_id;
quit;