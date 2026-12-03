```MAP
Dirsearch Master Academy/
│
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   ├── feature_request.md
│   │   └── question.md
│   │
│   ├── workflows/
│   │   └── markdown-lint.yml
│   │
│   └── pull_request_template.md
│
├── 01_Cheat_Sheet/
│   ├── Dirsearch_Cheat_Sheet.md
│   └── README.md
│
├── 02_Course/
│   ├── 01_Introduction.md
│   ├── 02_Web_Architecture_Basics.md
│   ├── 03_HTTP_and_HTTPS.md
│   ├── 04_URLs_Paths_and_Resources.md
│   ├── 05_Dirsearch_Installation.md
│   ├── 06_Dirsearch_Architecture.md
│   ├── 07_Command_Structure.md
│   ├── 08_Target_Specification.md
│   ├── 09_HTTP_Methods_and_Requests.md
│   ├── 10_Wordlists_and_Dictionary_Basics.md
│   ├── 11_Extensions_and_File_Discovery.md
│   ├── 12_HTTP_Status_Codes.md
│   ├── 13_Response_Analysis.md
│   ├── 14_Recursive_Discovery.md
│   ├── 15_Authentication_and_Sessions.md
│   ├── 16_Headers_Cookies_and_User_Agents.md
│   ├── 17_Proxy_and_Request_Routing.md
│   ├── 18_Filters_and_False_Positive_Handling.md
│   ├── 19_Threads_Rate_Limits_and_Performance.md
│   ├── 20_Output_and_Reporting.md
│   ├── 21_Configuration_and_Sessions.md
│   ├── 22_Troubleshooting.md
│   ├── 23_Best_Practices_and_Safe_Usage.md
│   ├── 24_Real_World_Workflows.md
│   └── README.md
│
├── 03_Dirsearch/
│   ├── Part_01_Introduction/
│   │   ├── 01_Introduction_to_Dirsearch.md
│   │   ├── 02_What_is_Dirsearch.md
│   │   ├── 03_Why_Dirsearch_Was_Created.md
│   │   └── 04_History_and_Evolution.md
│   │
│   ├── Part_02_Architecture_and_Request_Lifecycle/
│   │   ├── 05_Dirsearch_Architecture.md
│   │   ├── 06_How_Dirsearch_Works.md
│   │   ├── 07_Request_Lifecycle.md
│   │   ├── 08_URL_and_Target_Parsing.md
│   │   ├── 09_Wordlist_Processing.md
│   │   ├── 10_Request_Generation_and_Dispatch.md
│   │   ├── 11_Response_Processing.md
│   │   └── 12_Result_Classification_and_Queueing.md
│   │
│   ├── Part_03_Core_Features/
│   │   ├── 13_Target_Input_Methods.md
│   │   ├── 14_Single_and_Multiple_Targets.md
│   │   ├── 15_URL_Lists_and_STDIN.md
│   │   ├── 16_CIDR_and_Raw_Request_Input.md
│   │   ├── 17_Wordlist_Selection.md
│   │   ├── 18_Wordlist_Templates_and_EXT.md
│   │   ├── 19_Wordlist_Prefixes_and_Suffixes.md
│   │   ├── 20_Wordlist_Case_Transformations.md
│   │   ├── 21_Extension_Handling.md
│   │   ├── 22_Forced_and_Overwritten_Extensions.md
│   │   ├── 23_HTTP_Methods_and_Request_Body.md
│   │   ├── 24_Custom_Headers_and_Cookies.md
│   │   ├── 25_User_Agent_and_Randomization.md
│   │   ├── 26_Authentication_and_Proxy_Support.md
│   │   ├── 27_Recursive_and_Deep_Recursive_Scanning.md
│   │   ├── 28_Subdirectory_Inclusion_and_Exclusion.md
│   │   ├── 29_Status_Code_Filters.md
│   │   ├── 30_Response_Size_and_Content_Filters.md
│   │   ├── 31_Wildcard_and_Soft_404_Calibration.md
│   │   ├── 32_Threads_Retries_and_Rate_Control.md
│   │   ├── 33_Timeouts_and_Error_Handling.md
│   │   ├── 34_Output_Formats_and_Reports.md
│   │   ├── 35_Configuration_File.md
│   │   ├── 36_Scan_Sessions_and_Resume.md
│   │   ├── 37_Backup_File_Discovery.md
│   │   └── 38_Advanced_Dirsearch_Workflows.md
│   │
│   ├── Part_04_Advanced_Usage_and_Automation/
│   │   ├── 39_Advanced_Filtering_Strategies.md
│   │   ├── 40_Raw_HTTP_Request_Workflows.md
│   │   ├── 41_Authenticated_Content_Discovery.md
│   │   ├── 42_Virtual_Host_and_Host_Header_Testing.md
│   │   ├── 43_Proxy_Chaining_and_Intercepting_Proxies.md
│   │   ├── 44_Multi_Target_Workflows.md
│   │   ├── 45_Bash_Automation.md
│   │   ├── 46_Python_Automation.md
│   │   ├── 47_JSON_and_Machine_Readable_Output.md
│   │   ├── 48_Result_Validation_and_Deduplication.md
│   │   ├── 49_Troubleshooting_Complex_Scans.md
│   │   └── 50_Advanced_Operational_Workflows.md
│   │
│   ├── Part_05_Internals_and_Extensibility/
│   │   ├── 51_Project_Source_Code_Layout.md
│   │   ├── 52_Configuration_and_Defaults_Internals.md
│   │   ├── 53_Request_Backends_and_Concurrency.md
│   │   ├── 54_Result_Handling_and_Reporting_Internals.md
│   │   ├── 55_Python_API_Overview.md
│   │   ├── 56_Extending_Dirsearch.md
│   │   ├── 57_Debugging_and_Testing.md
│   │   └── 58_Contributing_and_Code_Review.md
│   │
│   └── README.md
│
├── 04_Reference/
│   ├── 01_Dirsearch_Command_Structure.md
│   ├── 02_Target_Input_Reference.md
│   ├── 03_Wordlist_Reference.md
│   ├── 04_Extension_Handling_Reference.md
│   ├── 05_HTTP_Methods_and_Request_Options.md
│   ├── 06_Headers_Cookies_and_Authentication.md
│   ├── 07_Recursion_and_Subdirectory_Options.md
│   ├── 08_Status_and_Response_Filters.md
│   ├── 09_Proxy_and_Network_Options.md
│   ├── 10_Threads_Rate_Limits_and_Timeouts.md
│   ├── 11_Output_Formats_and_Report_Options.md
│   ├── 12_Configuration_Reference.md
│   ├── 13_Session_Management_Reference.md
│   ├── 14_Common_HTTP_Status_Codes.md
│   ├── 15_Common_Web_File_Extensions.md
│   └── README.md
│
├── 05_Labs/
│   ├── Part_01_Basics/
│   │   ├── 01_Lab_Environment.md
│   │   ├── 02_Dirsearch_Installation.md
│   │   ├── 03_First_Dirsearch_Scan.md
│   │   ├── 04_Target_URL_and_Base_Path.md
│   │   ├── 05_Basic_Wordlist_Usage.md
│   │   └── README.md
│   │
│   ├── Part_02_Wordlists_and_Extensions/
│   │   ├── 06_Custom_Wordlists.md
│   │   ├── 07_Extension_Discovery.md
│   │   ├── 08_EXT_Token_and_Force_Extensions.md
│   │   ├── 09_Prefixes_Suffixes_and_Case.md
│   │   ├── 10_Multiple_Wordlists.md
│   │   └── README.md
│   │
│   ├── Part_03_HTTP_and_Authentication/
│   │   ├── 11_HTTP_Method_Selection.md
│   │   ├── 12_Custom_Headers.md
│   │   ├── 13_Cookie_Based_Authentication.md
│   │   ├── 14_Authenticated_Scan_with_Test_Account.md
│   │   ├── 15_Raw_Request_File.md
│   │   └── README.md
│   │
│   ├── Part_04_Recursive_Discovery_and_Filters/
│   │   ├── 16_Recursive_Scanning.md
│   │   ├── 17_Recursion_Depth_and_Status.md
│   │   ├── 18_Subdirectory_Scanning.md
│   │   ├── 19_Status_Code_Filtering.md
│   │   ├── 20_Response_Size_and_Text_Filters.md
│   │   ├── 21_Soft_404_and_Wildcard_Responses.md
│   │   └── README.md
│   │
│   ├── Part_05_Performance_and_Proxy/
│   │   ├── 22_Thread_Configuration.md
│   │   ├── 23_Rate_Limit_and_Retry_Handling.md
│   │   ├── 24_Timeout_and_Connection_Errors.md
│   │   ├── 25_HTTP_and_SOCKS_Proxy.md
│   │   └── README.md
│   │
│   ├── Part_06_Output_and_Real_World/
│   │   ├── 26_Save_and_Interpret_Reports.md
│   │   ├── 27_JSON_and_CSV_Results.md
│   │   ├── 28_Scan_Session_Save_and_Resume.md
│   │   ├── 29_Backup_File_Discovery.md
│   │   ├── 30_Web_Application_Content_Assessment.md
│   │   ├── 31_Multi_Target_Assessment.md
│   │   └── README.md
│   │
│   ├── Part_07_CTF_and_Training_Applications/
│   │   ├── 32_Local_Web_Application.md
│   │   ├── 33_DVWA_Content_Discovery.md
│   │   ├── 34_Mutillidae_Content_Discovery.md
│   │   ├── 35_TryHackMe_Dirsearch_Workflow.md
│   │   ├── 36_HTB_Web_Enumeration_Workflow.md
│   │   └── README.md
│   │
│   ├── Part_08_Automation/
│   │   ├── 37_Bash_Batch_Scanning.md
│   │   ├── 38_Python_Result_Processing.md
│   │   ├── 39_Repeatable_Assessment_Pipeline.md
│   │   └── README.md
│   │
│   └── README.md
│
├── 06_Quizzes/
│   ├── Part_01_Fundamentals/
│   │   ├── Answer_Key.md
│   │   └── Quiz_01.md
│   │
│   ├── Part_02_Wordlists_and_Extensions/
│   │   ├── Answer_Key.md
│   │   └── Quiz_02.md
│   │
│   ├── Part_03_HTTP_and_Authentication/
│   │   ├── Answer_Key.md
│   │   └── Quiz_03.md
│   │
│   ├── Part_04_Recursion_and_Filtering/
│   │   ├── Answer_Key.md
│   │   └── Quiz_04.md
│   │
│   ├── Part_05_Performance_and_Proxy/
│   │   ├── Answer_Key.md
│   │   └── Quiz_05.md
│   │
│   ├── Part_06_Real_World_and_Automation/
│   │   ├── Answer_Key.md
│   │   └── Quiz_06.md
│   │
│   ├── Part_07_Final_Exam/
│   │   ├── 01_Fundamentals.md
│   │   ├── 02_Wordlists_and_Extensions.md
│   │   ├── 03_HTTP_and_Authentication.md
│   │   ├── 04_Recursion_and_Filtering.md
│   │   ├── 05_Performance_and_Reporting.md
│   │   ├── 06_Real_World_and_Automation.md
│   │   ├── Answer_Key.md
│   │   ├── Certificate.md
│   │   ├── Final_Exam.md
│   │   └── README.md
│   │
│   └── README.md
│
├── 07_Pentest/
│   ├── Resources/
│   │   ├── Engagement_Workflow.md
│   │   ├── Web_Content_Discovery_Checklist.md
│   │   ├── Wordlist_Selection_Guide.md
│   │   ├── False_Positive_Validation_Guide.md
│   │   └── Reporting_Template.md
│   │
│   ├── 01_Web_Reconnaissance.md
│   ├── 02_Content_and_Directory_Enumeration.md
│   ├── 03_Dirsearch_Assessment_Workflow.md
│   ├── 04_Result_Validation.md
│   ├── 05_Risk_Analysis_and_Reporting.md
│   └── README.md
│
├── Assets/
│   ├── Banner/
│   │   └── repository-banner.png
│   │
│   ├── Diagrams/
│   │   ├── 01_Dirsearch_Architecture.png
│   │   ├── 02_Request_Lifecycle_and_Routing.png
│   │   ├── 03_Wordlist_and_Extension_Processing.png
│   │   ├── 04_Recursive_Discovery_and_Response_Filtering.png
│   │   └── 05_Pentest_Methodology_and_Learning_Roadmap.png
│   │
│   ├── Logos/
│   │   └── logo.png
│   │
│   └── Screenshots/
│       ├── 01-cheatsheet-preview.png
│       ├── 02-course-preview.png
│       ├── 03-dirsearch-preview.png
│       ├── 04-lab-preview.png
│       ├── 05-quiz-preview.png
│       ├── 06-answer-key-preview.png
│       ├── 07-custom-gpt-home.png
│       └── 08-custom-gpt-demo.png
│
├── .gitignore
├── .markdownlint.json
├── CODE_OF_CONDUCT.md
├── CONTRIBUTING.md
├── LICENSE
├── README.md
├── ROADMAP.md
└── SECURITY.md
```