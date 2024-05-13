**# Snowflake Context Functions**
**General Context (8)**
current_client()
current_date()
current_ip_address()
current_region()
current_time()
current_timestamp()
current_version()
sysdate()

**Session Context (10)**
all_user_names()
current_account()
current_role()
current_available_role()
current_session()
current_statement()
current_transaction()
current_user()
last_query_id
last_transaction

**Session Object Context (8)**
current_database()
current_schema()
current_schemas()
current_warehouse()
invoker_role()
invoker_share()
is_granted_to_invoker_role()
is_role_in_session()

**show functions like 'CURRENT%';**
    use role sysadmin; 
    use database my_db;
    use schema my_schema;
    use warehouse sap_load_wh;

# **How to use Set Variables**
    set my_wh = current_warehouse();
    select $my_wh;
    set (my_db, my_schema, my_wh) = (current_database(), current_schema(), current_warehouse());
    select $my_db, $my_schema, $my_wh;
    set my_search_path = current_schemas();
    select $my_search_path;
    select * from table(strtok_split_to_table($my_search_path,',')) f;

