# Create Database module based on the thrift IDL's
Jira Issue number: https://issues.apache.org/jira/browse/AIRAVATA-2523?filter=-1

The main task is to create database schemas for different users and resource allocation types like community, campus, third party etc

Description of the issue: https://issues.apache.org/jira/browse/AIRAVATA-1893
Commit id of pull request: 1793f4c3ccb7b60920743a56abe75b277c669c77

I made a proof of concept(POC) in which I made a resource allocation table using MySQL and accessed it using JDBC, Java Servlet, and JSP pages.

The POC is yet to be integrated with airavata.
 
I deployed a WAR file on the Jetstream instance for testing.
URL for the same is: http://129.114.17.184:8080/ResourceAllocator
If the row is successfully added, you will get a success message or else it would stay on the index page with an error message 'Could not insert'.

Other tasks achieved in this assignment: Setting up airavata locally


Future Tasks: Configuring deployment of airavata using ansible scripts, integrating database layer with other layers of resource allocator 