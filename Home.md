==Introduction==
This is a wiki to hold information about the performance testing framework. It contains details on the tools used, the parameters used for measurement, best practices, etc. 

==Overview==

===Methodology===
There are two areas where performance testing can be performed for SOTIAssist:

1. Server-side:
* Performance testing for REST API's measuring response times for normal load and extreme load of different types, API failure rates, stability, etc. 
* Database performance and the occurrence of database deadlocks (if any)
* Server statistics like CPU usage and memory for normal load and extreme load of different types. 

2. Client-side:
* Total page load time including DOM load, JS events, etc. 
* Page responsiveness to user action. 
* Client-side statistics like CPU and memory consumed by the browser during a  session. 


Client-side performance relies on API performance to an extent. However, with the complexity of modern UI frameworks, there are additional factors that can impact performance on the browser like asset download times, page rendering time, etc. Because of these factors, it is best to consider client-side performance testing as separate from server-side and to not rely overly on any one of them. 

===Tools Overview===

====Server-side performance testing with JMeter====

For server-side performance testing, JMeter is our preferred tool. It is also currently being used in SOTI for performance testing for MobiControl. Here is a brief overview of JMeter's features.

'''Features'''
* Open source with a simple GUI that allows for quick and easy scripting. 
* Platform independent, which ensures JMeter scripts can be created and invoked in any Windows or Linux OS. 
* Extensive library to simulate real-time loads and workflows. 
* Supports parsing of the JSON and XML which are typically used in web responses, allowing greater control to design workflows and if required, to perform basic checks against HTTP responses. Eg., Login tokens can be captured once and re-used throughout a session easily. 
* Allows users to create custom scripts in Groovy or Java to extend base functionality of the tool to execute complex workflows. 
* Detailed documentation for all modules is easily available. There is a large user-base for JMeter that ensures most queries or issues in the tool are easily addressed. 
* Easily extendable with its plugin library that allows official and user-created plugins to be imported. JMeter is also upgraded regularly to introduce new features.
* The PerfMon plugin can be easily added to JMeter and allows us to monitor server resources like CPU, Memory and disk usage easily without requiring any additional tools. 

====Reporting with InfluxDB and Grafana====

For storing test reports, we are using InfluxDB which allows us to store test results in a time-series database. This is helpful for maintaining a common repository for all test runs. This also allows us to compare the metrics for different test runs with each other and achieve greater insight into the performance impact of changes made over a period of time. 

Grafana is a reporting tool that easily integrates with InfluxDB and allows us to create dashboards and reports from the raw test results in InfluxDB. 

====Client-side performance testing====

<<TO BE DECIDED>>

==Implementation==

===Server-side (JMeter)===

JMeter Version = V5.0 r1840935
JMeter Plugin Manager = Installed
JMeter Plugins:
* Custom Thread Groups

Rather than provide training for JMeter tool, which is extremely vast, this section will focus on describing the what's, how's and why's of the JMeter modules that are being used in this framework and how it all comes together. 

====Reference====

Here are a few initial resources that can be used to gain an initial understanding of the JMeter tool and the components we are using to design test scripts in this framework

[https://octoperf.com/blog/2018/03/29/jmeter-tutorial/ Basic Tutorial to JMeter GUI and basic features]

[https://jmeter.apache.org/usermanual/component_reference.html JMeter Component Reference - Samplers and Controllers]

[https://www.blazemeter.com/blog/how-different-teams-can-work-on-the-same-jmeter-script Modularizing JMeter scripts]

[https://octoperf.com/blog/2017/03/09/how-to-extract-data-from-json-response-using-jmeter/#example-json-paths How to use patterns to extract data from JSON responses using JSON Extractor in JMeter]

[https://docs.influxdata.com/influxdb/v1.8/ InfluxDB documentation]

[https://grafana.com/docs/grafana/latest/ Grafana documentation]

[https://docs.influxdata.com/telegraf/v1.17/ Telegraf documentation]

====Library Structure====

The performance test script library is split into the following parts:
* Fragments - Fragments contain the test script implementing each API. 
* TestData - This contains CSV files for static test data used during testing. Auto-generated test data files are also stored in this folder. 
* Results - This folder stores the XML and CSV results at the end of test execution. The result files are only to serve as backup in cases where results are not uploaded properly to the InfluxDb database. 
* Include - This folder includes any libraries that need to be referenced as external libraries to run the performance test. This is done only in scenarios where we do not wish to add external dependencies into the JMeter "lib" folder. 
* Groovy - External groovy scripts referenced during test execution. In the uploaded project, this would only contain the custom 'influxDbWriter.groovy' which is being used to upload custom test metrics to InfluxDb. 
* ExecutionAreas - Test plans are located under ExecutionAreas. They are designed using the individual fragments depending on the test area.

====JMeter Testing Framework====

To ensure easy maintainability and reusability of test steps, there is a level of isolation between the JMeter scripts for test definition and the ones for test execution.  Here is a basic overview followed by a breakdown of each item. 

=====Test Definition=====

We maintain test definition at the individual API level under the '''Fragments''' folder. 

Here is the structure followed for maintaining test fragments. The detailed description for each item is provided below: 

'''Test Plan'''<sup>[[#td_1|1]]</sup>
* '''Test Fragment'''<sup>[[#td_2|2]]</sup>
** '''Simple Controller''' with basic title<sup>[[#td_3|3]]</sup>
*** '''HTTP Request Sampler''' with details of the API including path, parameters, etc.<sup>[[#td_4|4]]</sup>
**** (Optional) Post-processors, if required to extract any information from the API response.<sup>[[#td_5|5]]</sup>
* '''Thread Group''' to quickly check the fragment definition is correct<sup>[[#td_6|6]]</sup>
** '''User Defined Variables''' Config Element to store variables required for running the fragment<sup>[[#td_7|7]]</sup>
** (Optional) Additional setup calls to be made to fetch data from other API's using '''Include Controllers'''<sup>[[#td_8|8]]</sup>
** '''Module Controller''' pointing to the Simple Controller in the test fragment to execute the test definition. For some API's, we may add parent '''Logic Controllers''' or '''Loop Controllers''' to check iteration works properly or that test definition works fine for multiple kinds of data <sup>[[#td_9|9]]</sup>
** '''Debug Sampler''' to debug parameters are populated properly during execution <sup>[[#td_10|10]]</sup>
** '''View Results Tree''' Listener to check the results<sup>[[#td_11|11]]</sup>

<div id="td_1"><sup>1</sup>'''Test Plan''':</div> The test plan is the header node under which everything resides in JMeter. It cannot be removed. The name can be confusing in this case, as we are only defining reusable test steps to be used for test execution. The actual test plan for execution in our case is defined under the '''ExecutionAreas''' folder. 

<div id="td_2"><sup>2</sup>'''Test Fragment''':</div> 
* The '''Test Fragment''' in JMeter is unique as it allows us to define reusable 'fragments' that can be invoked in other JMeter script files using an '''Include Controller'''. 
* Using Test Fragments allows us to create isolated scripts for each API under SOTIAssist individually and standardize the way in which they are invoked and tested during test execution.

<div id="td_3"><sup>3</sup>'''Simple Controller''' with title:</div>
* The '''Simple Controller''' is a basic form of creating categories / hierarchies that allows for easy readability of JMeter's otherwise confusing tree-structure. The Simple Controller is also frequently used to group items together that can be executed together by invoking the header Simple Controller later. 
* In our case, the Simple Controller only serves as a way of making the script more readable when we view it on JMeter. 

<div id="td_4"><sup>4</sup>'''HTTP Request Sampler''':</div>
* The '''HTTP Request Sampler''' is the sampler that is used for making any HTTP Request - GET, PUT, POST, DELETE - for all data types, whether JSON, XML, or multi-form data. As such, it is the most frequently used Sampler in our test scripts. It is recommended that you read the documentation for [HTTP Request|https://jmeter.apache.org/usermanual/component_reference.html#HTTP_Request] at least once to get an idea about all that it is capable of. This Sampler is used to create the test definition for each API. 
* There are a few conventions that are followed while maintaining API's in HTTP Request Samplers:
** '''Name''': This is the name that shows up on the test report dashboard so it is important that the name convey exactly what API is being invoked. The convention for Name is usually <<API Name>> - <<API Path>>. In cases where the path contains a variable, we represent the variable as {variable}, rather than as ${variable} as that would resolve the variable and mess up the test report. Eg., for the API with variable, we have the name as 'Get API - /this/is/the/path/{variable}'.
** '''Protocol''': This is '''http''' or '''https''' depending on application protocol. 
** '''Server Name or IP''': This is the host that is invoked. This should ALWAYS be parameterised as '''${serverName}''' to ensure the fragment is reusable. We never hardcode server details as that is a recipe for disaster, especially in our case, where we have so many test fragments and test execution scripts to maintain. The '''serverName''' should always be specified during test execution. 
** '''Port''': Same as above. This should always be parameterized as '''${port}'''
** '''Method''': This is self-explanatory. The right method (GET / PUT / POST / DELETE, etc.) should be selected from the dropdown
** '''Path''': This is the API path. In case of paths that contain parameters, this would contain the parameter to be resolved. Eg., for the API with variables in the path set during execution (usually for ID's for any dynamic updates to path during execution) , we would have the path as '/this/is/path/${variable}' where the  parameter will be resolved during test execution into a specific value passed to the script.
** '''Parameters''': For API's that use parameters, this is where the parameters would be added, one after the other. All API parameters should be parameterized and they should NEVER be hardcoded. The values for the parameters should always be passed during execution. During execution, these parameters are passed in either through '''User Defined Variables''' or '''User Parameters'''.  Eg., for Login API, the following parameters may be required - client_id, username, password. In the test fragment for Login API, all of these are parameterized as ${client_id}, ${username}, ${password}. 
** '''Body Data''': In case of some POST or PUT requests, the JSON body data will need to be specified as text, rather than as parameters. In this case, the process should be the same as that for Parameters. There should be no hardcoding of body data. Eg., for the API with 2 keys in JSON Request body, we need to the Body Data in the test fragment is defined as {"key1": "${key1}","key2":"${key2}"} As can be seen from this example, the parameter can be enclosed in single or double quotes wherever the body parameter requires string data is to be passed in. In cases, where integer or boolean values are required, the quotes should be omitted. 

<div id="td_5"><sup>5</sup>'''Post-processors''':</div>
* Post-processors are used in JMeter to analyze response data or response headers and derive necessary information from them. This information can be used to store variables or parameters for later use, or it can be used for assertions for functional testing. 
* Usually, post-processors are used for extracting data that can be reused for future tests. This is especially relevant for workflow-heavy applications with a ton of microservices to get and set data. 
* In most cases, we use JMeter's '''JSON Extractor''' to extract specific parameters from the response. However, there are cases where we need to process data in very specific ways in which case we use a '''JSR223 PostProcessor''' and write code (mostly Groovy or JavaScript) to process the data. 
** In some cases, this would be a single value. Eg., for a Login API, we can extract the token from the response so it can be used for authenticating future requests. 
** In other cases, we need to extract multiple values and store them for use later. This is a slightly more involved process that requires us to capture a comma-separated list of all values in a single JMeter variable using '''JSON Extractor'''. Later, where the list needs to be parsed, we use a '''JSR223 Sampler''' or a '''JSR223 PreProcessor''' to convert it into a list object.

<div id="td_6"><sup>6</sup>'''Thread Group''':</div> 
* The thread group is a JMeter component, that is used to manage execution. No. of concurrent users, ramp-up time, etc. can be specified in Thread Group parameters to manage test execution for multiple scenarios and for multiple load types. Thread group definitions will be covered in more detail under the Test Execution section. 
* For test fragments, we use this thread group only to verify our test definition, and not for test execution. It is recommended to always run a test after making changes to the test definition. You can think of this as Unit Tests for our JMeter test fragments.

<div id="td_7"><sup>7</sup>'''User Defined Variables''':</div>
* User Defined Variables are a JMeter component that is used to store variables that are used across any thread group. More details about the use of User Defined Variables vs. User Parameters will be explored in the Test Execution section. 
* For Test Fragments, we primarily use User Defined Variables to set static variables that can be used to test the fragment. Mostly, it would be environmental parameters like serverName, port, client_id. In cases where some test data can be hardcoded, we can also set that as a User Defined Variable in the fragment.  Note that this should only be done for test fragments for ease of use, and should never be done for test execution scripts where we would be fetching this data from database or other API's. 

<div id="td_8"><sup>8</sup> '''Include Controllers''' and other setup components to test the fragment:</div>
* In many cases, API's cannot really be tested in isolation. This could be because they require some real-time data that is too specific, and we need to verify that the test fragment works properly when it is using data fetched from another API. So, while testing this API, we would ideally be testing how well it synergizes with realtime data. A simple example here is to an API that initiates the checkout flow for an ecommerce application. Before checkout can be initiated, items need to exist in the user's cart. So, to test the fragment for checkout, we need to ensure items are added to cart first. To simulate this,  the thread group could contain.:
** '''Simple Controller''' as a parent, as this is how it would be defined during test execution
*** '''Include Controller''' to invoke the setup API. In our example, this is where items are added to cart. 
*** '''User Parameters''' to use the test data fetched above and set parameters for the subsequent test. 
*** '''Module Controller''' to run the test. More on this in the next point. 
* The above structure mirrors the way we would be using this API in our execution scripts, so it ensures our scripts are stable and robust whenever there are changes in the application. 
* Another kind of setup would be to test looping where the application iterates through data. While the API fires once for each call, we need to ensure that it works correctly when it is running in a loop. Eg., consider a page on an ecommerce application listing top selling products per category. The implementation ensures the same API to fetch top selling products is executed multiple times for each category. To simulate this, the structure is similar to the one mentioned above:
** '''Include Controller''' to invoke the API that gets the list to be iterated. In our example, this would be the fragment to fetch all categories andset the variable to contain comma separated list of all watchers. 
** '''Simple Controller''' as a parent, as this is how it would be defined during test execution
*** '''User Parameters''' to use the test data fetched above and set parameters for the subsequent test. 
*** '''Loop Controller''' to run the test over a loop. The loop count is also set dynamically based on the test data fetched above. 
**** '''JSR223 Sampler''' to programmatically extract specific Id from the comma separated list. This is very basic custom code to fetch an item from a list and can be maintained in Groovy, Java or JavaScript. 
**** '''Module Controller''' to run the test with the Id fetched in the previous step. 

<div id="td_9"><sup>9</sup>'''Module Controller''':</div>
* The module controller is a JMeter component that allows us to call other elements (usually, other controllers) in the JMeter test plan. It is a great way of keeping elements reusable and preventing duplication across the test plan. 
* We heavily use the Module Controller, both in the test fragment and in our test execution scripts. In both cases, we point the module controller to the controller containing the test definition. In the test fragment, that would be the Simple Controller defined under the Test Fragment. 

<div id="td_10"><sup>10</sup>'''Debug Sampler''':</div> 
* Usually, when you execute a JMeter script, the standard set of listeners does not allow us to see the values of variables and properties that are set during execution. This can make it really hard to debug errors or strange behavior observed while running our tests. The '''Debug Sampler''' allows us to capture this information and view it in the '''View Results Tree''' listener. 
* For test fragments, the Debug Sampler is essential, especially for API's that use or save a lot of test data, and where we need to test loops. 
* It should not be enabled during actual test execution as it is an additional overhead that can slow test execution down. 

<div id="td_11"><sup>11</sup>'''View Results Tree''' Listener:</div>
* The '''View Results Tree''' listener is the most detailed listener available for JMeter. It allows us to see the request and response details for each individual call made by JMeter during a run. This is extremely useful while debugging test fragments or issues in our test scripts. 
* It is useful to check the requests and responses and the JMeter variables set while testing fragments. It is not recommended to keep this listener active while doing actual performance test execution.

=====Test Execution=====

Test execution tries to mimic functional test scenarios as much as possible. Using the test fragments created for individual API's, we try to duplicate the sequence and frequency of API calls invoked from the SOTIAssist frontend client when certain scenarios are executed. The execution areas can be found under the '''ExecutionAreas''' folder. 

Here is the structure followed for maintaining test execution files. This is an abstract, generic structure. The structure of each scenario varies depending on the way in which API's are invoked in that scenario. The detailed description for each item is provided below: 

'''Test Plan'''<sup>[[#te_1|1]]</sup>
* '''User Defined Variables''' called Global Variables in most scripts<sup>[[#te_2|2]]</sup>
* '''Test Fragment''' called Test Definition in most scripts<sup>[[#te_3|3]]</sup>
** '''Include Controller''' for each API that will be invoked in the script<sup>[[#te_4|4]]</sup>
* '''Thread Group''' that will determine the load profile of test execution<sup>[[#te_5|5]]</sup>
** '''CSV Data Set Config''' Config Element read login credentials for users<sup>[[#te_6|6]]</sup>
** Login API '''Include Controller'''<sup>[[#te_7|7]]</sup>
** (Optional) '''JDBC Connection Configuration''' for SQL Server Configuration in case test data needs to be fetched from the database<sup>[[#te_8|8]]</sup>
** '''HTTP Header Manager''' to set generic headers that will be used for all API calls to follow<sup>[[#te_9|9]]</sup>
**'''Simple Controller''' /  '''Loop Controller''' as parent for test execution API calls<sup>[[#te_10|10]]</sup>
*** (Optional) '''JDBC Request Sampler''' to fetch test data from database in some scenarios<sup>[[#te_11|11]]</sup>
***(Optional) '''Transaction Controller''' to maintain separate containers for different scenarios executed under the same loop or same header<sup>[[#te_12|12]]</sup>
****'''JSR223 Sampler''' to set the JMeter variable that contains the name of the scenario that will be uploaded to InfluxDb for reporting.<sup>[[#te_13|13]]</sup>
**** (Optional) Additional controllers like '''Loop controllers''' or '''Simple Controllers''' to set up test parameters for API's, before they can be invoked <sup>[[#te_14|14]]</sup>
**** '''Module Controllers''', each pointing to API calls under the Test Definition in the desired sequence for the scenario. <sup>[[#te_15|15]]</sup>
** '''JSR223 Listener''' that points to the '''influxDbWriter.groovy''' script in the '''/Groovy''' folder. This script uploads execution report for each sample to the InfluxDb report database.<sup>[[#te_16|16]]</sup>
** '''Summary Report''' that writes a backup execution report to an XML file under the '''/Scripts/Results/''' folder.<sup>[[#te_17|17]]</sup>

<div id="te_1"><sup>1</sup>'''Test Plan'''</div>
* The Test Plan is the parent or the highest node for any JMeter test script, as mentioned [[#td_1|above]].
* For the test execution scripts that contain multiple thread groups, there is a setting on the Test Plan called '''Run Thread Groups consecutively''' that should be enabled. This ensures that when we have multiple scenarios executing in multiple thread groups (Eg., LoadIncident test script), execution for scenarios does not overlap each other. One thread group for one scenario executes, and then once it is done, the next one begins. 

<div id="te_2"><sup>2</sup>Global Variables ('''User Defined Variables''')</div>
* During test execution, there are multiple global parameters, both environmental and functional, that can be defined once on the highest level so they apply across the entire test plan. In JMeter, there is the option to define these variables under the Test Plan itself. However, we are keeping this explicitly defined as '''User Defined Variables''' component under the test plan to ensure it is not hidden or ignored and is visible to anyone looking at the script as something that should be updated properly. 
* Some common global variables that would always be there for any test execution script are:
** serverName: This is the hostname of the application endpoint
** port: Port for the application endpoint. 
** client_id: Valid Client Id (if required).  
** thinkTime: This is the wait time for the test script. Wait time can be added for all children of any parent controller (Simple Controller, Loop Controller, Transaction Controller, etc.) Depending on the script, these '''Think Time''' components can be added or removed to ensure test script execution proceeds at a steady pace and it does not overload the server with irrationally heavy loads. We usually keep Think Time components for script actions that do a lot of processing (like loops) or at the end of the test script to introduce a wait between one execution run of a scenario and the next. Usual wait times configured in our test scripts are 1s (1000 ms) - 3s (3000 ms)
** reportFileName: This is the name used for the Run ID in the test execution report. The convention is to pass it in with the '''runName''' property from the execution batch file (more on this later) and append timestamp of execution start. Eg., for a script to test the loading of a product page, this can be configured as '''${__P(runName,LoadProduct)}_${__time(dd_MM_yyyy_hhmmss)}'''
** JMX_Directory: This is a static variable used to store the path of the JMeter script folder. 
** noOfUsers: This determines the no. of concurrent users for the execution run. This value is also passed to the test execution report. The convention is to pass it in with the '''noOfUsers''' property from the execution batch file. 
** area: This value is used to pass the test area for the Area value in the test execution report. 
** version: This is used to pass the version number for the Build value in the test execution report. 
* Depending on the execution area, there could be other variables. For example, for the LoadIncident script, we have the '''incidentCount''' variable that stores the no. of incidents to be loaded per user.
 
<div id="te_3"><sup>3</sup>Test Definition ('''Test Fragment''')</div>
* This component is a list of '''Include Controllers''' used to point to the API fragments from the '''Fragments''' folder for the API's that will be used in the scenarios. 
* It is maintained as a Test Fragment because it is intended to be a library of API fragments that will be invoked from the scenarios under the Thread Group(s). It is not intended to be executed directly, so it can even be kept in Disabled state without any issues. 

<div id="te_4"><sup>4</sup>'''Include Controllers'''</div>
* '''Include Controller''' is used in JMeter to load external test fragments. This allows for reusability of the same fragment across multiple test execution scripts, and allows for a clear isolation between test definition and test execution. 
* The reason for keeping this structure is that the files in Include Controllers is so that we only have one place where all external files are loaded. In one execution script, there could be multiple scenarios which use the same API's. In a case like this, rather than include the same fragment multiple times in multiple scenarios, we only need to point the scenario to the Include Controller under the Test Fragment. 

<div id="te_5"><sup>5</sup>Test Execution ('''Thread Group''')</div>
* The '''Thread Group''' is the parent component for all execution scenarios. 
* The '''Thread Group''' determines the load profile of the execution run: no. of concurrent users, no. of loops, ramp-up times, etc. There are advanced options like the Ultimate Thread Group that allow for granular and graphical load shaping (bell curve, sawtooth, etc.) For our purposes, we are using the simple Out-of-The-Box Thread Group for now. 
* The following parameters are used for Thread Groups in out framework: 
** '''Action to be taken after a Sampler Error''': We stick to the default value of '''Continue''' because we do not want execution to stop because of any error. 
** '''Number of Threads (users)''': This should NEVER be hardcoded. We always pass this in through the execution batch file with the '''noOfUsers''' property. 
** '''Ramp-up period''': The ramp-up period is basically the time at the start of the script over which the total no. of users will be 'loaded'. For example, if we have No. Of Users as 10, and ramp-up period as 30 seconds, a new user will be introduced every 3 seconds (30 / 10). So JMeter will start execution with 1 user at the start of execution, introduce second user after 3 seconds, the third after 6 seconds, and so on. We keep this value at 60 seconds as a static value as there has been no need to change this so far. 
** '''Loop Count''': This is where we specify how many times the thread group should execute. In our case, the convention is to run loops using the '''Loop Controller''' rather than with Thread Groups, so this value would be 1 for existing scripts. 
** '''Scheduler''': This is an option that can be used to run the thread group for a specific duration, rather than for a no. of loops. In this case, the execution would recursively continue for the specified time and then terminate at the end of that time period regardless of whether a scenario was completely executed or not. Currently, we use this option only for the CreateIncident execution scripts where we run the test scripts to create and update incidents over 1 hour (3600 seconds). 

<div id="te_6"><sup>6</sup>'''CSV Data Set Config''' to read login credentials</div>
* '''CSV Data Set Config''' is a Config Element in JMeter that allows test data to be read from CSV files and stores in JMeter variables to be used in test scripts. 
* Login credentials usually need to be maintained as static data as it is not really possible (in most cases) to fetch this information through any application API calls. In our case, we store them in a CSV file in the TestData folder ('''/TestData/LoginTestData.csv'''). 
* The following details are read from the CSV file - userName, password. This value should be accurate, as any errors in this data will result in authentication failure and a possible 403 failure response for all API's invoked for a scenario. 
* The following configuration is maintained for the CSV Data Set Config to prevent any failures due to file processing: 
** '''Ignore first line''': This is set to '''True''' as the first row in our CSV test data files always has the column headers. 
** '''Delimiter''': Always set to comma (,) 
** '''Recycle on EOF''': Set to '''True'''. This is to ensure there are no failures in a case where no. of users is specified as more than the no. of credentials in the CSV file. In such a case, during execution, JMeter will start reading again from the first entry once it reaches the end of the file.

<div id="te_7"><sup>7</sup>Login '''Include Controller'''</div>
* All scenarios in most applications currently require a logged-in user. So, before we start any scenario, we run the '''Login''' API call so that user is logged in and valid token is acquired. 

<div id="te_8"><sup>8</sup>'''JDBC Connection Configuration''' for SQL Server Configuration</div>
* In some scenarios, the fastest way to fetch test data is to query the database. The downside of this approach is that any changes in database schema can require a change in the script, which is not desirable. So, we must always ensure that we are using database queries as a last resort, and that the query scripts are not bloated or over-complicated. 
* For cases where we need to query SQL Server, there is some configuration that needs to be done in JMeter:
** A .jar file that contains the libraries to communicate with SQL Server should be present in the '''/Include''' folder. 
** This .jar file needs to be copied into the '''/lib''' folder of the JMeter application, and JMeter needs to be restarted once, for the .jar file to be associated with it. 
** Under the '''JDBC Connection Configuration''' component, details of the SQL Server and the driver should be added: 
*** '''Variable Name for created pool''': This will set the name of the connection pool when JMeter connects to SQL Server. It should be a unique value that will be used in '''JDBC Request''' Samplers later in the script to query the database. 
*** '''Database URL''': This is the database server  and database specified as a JDBC connection string. The format is '''jdbc:sqlserver://<<SQL_SERVER_NAME>>;DatabaseName=<<SA_DATABASE_NAME>>;''' For example, for a Microsoft SQL Server database at 'testdbserver\SQLEXPRESS' and where  database name is 'TestDB', this would be the connection string: jdbc:sqlserver://'testdbserver\SQLEXPRESS;DatabaseName=TestDB;
*** '''JDBC Driver Class''': This depends on the type of database configured for the application. Eg., for Microsoft SQL Server, it is '''com.microsoft.sqlserver.jdbc.SQLServerDriver'''
*** '''USername''': SQL Server username
*** '''Password''': SQL Server Password
* The data for JDBC COnnection COnfiguration can also be stored as JMeter variables, in case multiple database servers and databases need to be queried. 

<div id="te_9"><sup>9</sup>'''HTTP Header Manager''' to set basic headers</div>
* The '''HTTP Header Manager''' is a JMeter component that allows us to specify the headers that should be used in HTTP Requests in one place, after which they will be applied to all HTTP Requests at the same node-level and lower nodes. 
* There might be a set of headers that would most likely be common across all API calls in any application, so we add them right at the start of test execution. Eg., For a web application that primarily uses JSON based API's and Oauth2 authentication, the following headers may be common across all requests
** Content-Type: application\json 
** User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/76.0.3809.100 Safari/537.36
** Authorization: Bearer ${token}
*** The ${token} parameter is set by the Login API call. When token is refreshed, the Refresh Token API call updates this value with a fresh token so the header always reflects the latest value. 

<div id="te_10"><sup>10</sup>'''Simple Controller''' /  '''Loop Controller''' as parent for test scenario execution</div>
* To keep scripts readable and clear to anyone viewing it with fresh eyes, we usually add a '''Simple Controller''' with scenario name or test area name and add other Transaction Controllers or Loop Controllers for the scenario under it. 
* Quite a few scenarios in performance testing require executions to run in a loop. In some cases, we may choose to forgo the Simple Controller, and directly add the '''Loop Controller''' after the configuration elements added above. How we structure the test plan depends on the scenarios that are to be executed and their complexity. 

<div id="te_11"><sup>11</sup>'''JDBC Request Sampler''' to fetch test data from database</div>
* If we need to fetch data from database, we need a '''JDBC Request Sampler''' to do that. This sampler uses the connection pool created with the '''JDBC Connection Configuration''' mentioned earlier, to query the database and store the result data. 
* The following details should be kept in mind: 
** '''Variable Name of Pool...''': This should be the same as the name specified under the JDBC Connection Configuration
** '''QUery Type''': As we are using it to query data only, this would always be '''Callable Statement'''
** '''SQL Query''' field: This should contain the SQL query to be executed. JMeter allows us to pass JMeter variables and properties in the script which makes it easier to query for specific data. For example, consider we need to test loading product details for a particular category that has a unique category Id. Before running SQL query, we run the 'Get Category' API call and store a Category ID under the 'categoryId' variable. Now, we can use this JMeter variable in our SQL query without any issues as : SELECT ... FROM ... WHERE categoryId = '${categoryId}'
** '''Variable Names''': THis is the name of the JMeter variable that should contain the result from the SQL Query. 
** '''Handle Resultset''': This option has to be set depending on the type of data we are querying for.
*** If it is a single String value that we are querying for, this value can be set as '''Store as String''' which would store it as a simple JMeter variable. 
*** If we are querying for a list of values (which is usually the case), we should select '''Store as Object''' here, which would store the result under multiple variables. For example, we are running query to fetch 50 products and we have specified Variable Names as 'productId'. In this case, after SQL Query is executed, the 50 products will be stored under 50 variables named productId_1, productId_2,...productId_50. 

<div id="te_12"><sup>12</sup>'''Transaction Controller''' to maintain separate containers for different scenarios</div>
* '''Transaction Controllers''' can be quite powerful in terms of analyzing results and getting overall statistics in JMeter. They are used to group test steps together into scenarios. Test reports can be used to report aggregate performance of the Transaction Controller rather than for individual API calls. 

<div id="te_13"><sup>13</sup>'''JSR223 Sampler''' to set the JMeter variable that contains the name of the scenario</div>
* This is a specific step that needs to be added before executing any scenario. We are currently grouping multiple scenarios under a single JMeter test plan or under a single thread group, for convenience and easy maintenance. Due to this, however, we cannot use '''User Defined Variables''' to store scenario names in the same way we do for other values in Global Variables, as the scope of User Defined Variables is global across the test plan and these values cannot be updated as execution progresses. 
* Using a JSR223 Sampler to set the '''scenario''' parameter is just an easy way to get around this constraint. The script itself is simply - 'vars.put("scenario","SCENARIO_NAME")'. 

<div id="te_14"><sup>14</sup>Parent controllers - '''Loop Controllers''' / '''Counters''', '''Simple Controllers''' / '''User Parameters''' to set up test parameters for API's</div>
* As briefly described under the [[#Test Definition]] section, there are many considerations while executing an API, broadly on two fronts -A) regarding the parameters that need to be set for it, and / or B) managing the execution of the API in a loop. 
*  Setting the correct parameters or additional headers / details before invoking an API is done under a '''Simple Controller'''  with the following components:
** '''User Parameters''' PreProcessor to set the necessary values for the API. NOTE that ALL parameters for an API SHOULD be set before executing it. If the value for any parameter is not specified, it will error out on the server side. 
** '''HTTP Header Manager'''  with any specific headers to be used ONLY for this particular API call. 
* For looping over a list of values during execution, we need to run a loop and maintain a counter so we can safely iterate through the list. This is achieved using a '''Loop Controller''' as the parent with no. of loops defined (either by fetching data during execution or through Global Variables) 
** '''Counter''' Config Element can be added in cases where we need to keep track of the current iteration of a loop and use that to set or fetch some data. For example, if we fetch a list of 50 products from the database which are maintained in 50 JMeter variables. When we run the loop to load products, we use the Counter to determine which product needs to be loaded. 

<div id="te_15"><sup>15</sup>'''Module Controllers''' to invoke API's</div>
* As mentioned [[#td_9|earlier regarding Module Controllers]], the Module Controller is used to call the included test fragment for the API under the Test Fragment section. 
* The Module Controller executes the API with the parameters and headers set in the last point. This is a critical reason to ensure there is not static data defined in the test fragment for the API. All parameters should be passed in at the time of execution to ensure the right call is being invoked. 

<div id="te_16"><sup>16</sup>'''JSR223 Listener''' that points to the '''influxDbWriter.groovy''' script</div>
* This framework is using InfluxDb, a timeseries database, to store the test results for performance test execution. JMeter has native support to upload results to InfluxDb using its '''Backend Listener'''. However, this option only allows us to upload Summary results that are aggregated over time. Individual API call responses (whether success or failure or error) are not uploaded with the Out-of-The-Box Backend listener. 
* To upload the raw detailed results of test execution, a custom Groovy script has been created, which reads each individual result for each and every test step executed by JMeter and uploads it to the InfluxDb database with timestamp and other identifying tags (more on tags in the Test Reporting section). 
* The Groovy script - '''influxDbWriter.groovy''' exists in the '''/Groovy''' folder of the framework. Care should be taken that the script is always maintained properly. As this script executes outside test execution, if there are any script errors preventing upload to InfluxDb, it will not show up during test execution. It will only become apparent when we check reports for the test run and find it missing. 

<div id="te_17"><sup>17</sup>'''Summary Report''' that writes a backup execution report to an XML file </div>
* The '''Summary Report''' listener in JMeter allows the option to export test execution results to an XML or CSV report. The XML report allows for more information to be maintained, and so we have opted to use the XML report for our setup. 
* The XML report is intended only as a backup, in case there are issues with uploading results to InfluxDb. In such a scenario, rather than re-run performance tests again (which is a costly proposition in terms of time), it would be easier to parse the XML report and upload its results to InfluxDb. 
* NOTE that apart from the Summary Report and the JSR223 Listener for influxDbWriter, no other listener should be active in the test script. Especially the '''View Results Tree Listener should NEVER be active during test execution'''.

======Batch file execution======

To execute multiple scenarios in one execution run, we are currently going with the simplest possible solution, that of using a batch file. The batch file can be found under the parent folder for JMeter scripts. The sequence of actions for the batch file is very basic:
* Go to '''/bin''' folder for JMeter
* Execute the test script in the project folders with the correct properties. 
* Wait for 60 seconds before executing each script. 

The location of JMeter application and the scripts folder will vary depending on the machine. So, this file '''MUST BE UPDATED''' before every execution test run with the correct paths. This is not an ideal solution and will be updated to be more robust in the future. 

The batch file uses JMeter's command line options to run the test scripts. The basic format for command-line execution that we use is: 

<code> jmeter -n -t <JMX_SCRIPT_FILE> -J<PROPERTY_1>=<PROPERTY_VALUE> -J<PROPERTY_2>=<PROPERTY_VALUE>...</code>

More details regarding JMeter's command line parameters can be found in their  [https://jmeter.apache.org/usermanual/get-started.html#non_gui Reference Documentation]

The properties passed in during test execution are:
* noOfUsers: No. of concurrent users for the test run.
* version: Version of the product under test.
* runName: Report prefix for the test report. Base convention is to use the Execution Area. 