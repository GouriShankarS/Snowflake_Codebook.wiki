WITH base_data AS (
    -- Deduplicate and rank by created date
    SELECT DISTINCT
        member_id,
        pre_auth_id,
        pre_auth_number,
        created_date
    FROM pre_auth_table
),
ordered_data AS (
    SELECT *,
        ROW_NUMBER() OVER (PARTITION BY member_id ORDER BY created_date) AS rn
    FROM base_data
),
recursive_flags AS (
    -- Anchor: first record is always New
    SELECT
        member_id,
        pre_auth_id,
        pre_auth_number,
        created_date,
        rn,
        created_date AS last_new_date,
        'New' AS pathway_flag
    FROM ordered_data
    WHERE rn = 1

    UNION ALL

    -- Recursive step: apply 9-month rule from the most recent "New"
    SELECT
        o.member_id,
        o.pre_auth_id,
        o.pre_auth_number,
        o.created_date,
        o.rn,
        CASE
            WHEN o.created_date > DATEADD(MONTH, 9, r.last_new_date)
                THEN o.created_date  -- This becomes the new reference date
            ELSE r.last_new_date     -- Carry forward previous reference
        END AS last_new_date,
        CASE
            WHEN o.created_date > DATEADD(MONTH, 9, r.last_new_date)
                THEN 'New'
            ELSE 'Existing'
        END AS pathway_flag
    FROM ordered_data o
    JOIN recursive_flags r
        ON o.member_id = r.member_id
       AND o.rn = r.rn + 1
)
SELECT
    member_id,
    pre_auth_id,
    pre_auth_number,
    created_date,
    pathway_flag
FROM recursive_flags
ORDER BY member_id, created_date;
