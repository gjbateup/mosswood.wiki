The structure for SQL Procedures and Functions is set to ensure certain information is passed back to the data modules. In principle, all processing should be done in Stored Procedures, and all called from data modules (Java/PhP) done through Stored Procedures with limited access to views and tables.

    CREATE DEFINER=root@% PROCEDURE taurus.post_scenario_version
    (
        IN  in_access_token             CHAR(40),  /* all procedures should have the access token as their first input */
        IN  in_project_id               INT(11),   /* For procedures requiring project access, as applicable, */
        IN  in_scenario_id              INT(11),   /* These variables next */
        IN  in_version_id               INT(11),
        IN  in_OtherParm                CHAR(45),  /* Then other paramameters */
        IN  in_new_version_or_scenario  INT(1),    /* Flags should be last */
        OUT out_project_id              INT(11),   /* For procedures returning say entry id...these should be next */
        OUT out_scenario_id             INT(11),
        OUT out_version_id              INT(11),
        OUT out_status_code             INT(3),    /* For passing back information about failure */
        OUT out_status_message          CHAR(50)   
    )
    thisSP:BEGIN 

     /* All the code here

     LEAVE thisSP /* to stop when there is an error */

    END`

[[Error Codes]]