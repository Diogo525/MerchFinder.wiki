The JSP file index.jsp is very simple:
- it contains the HTML code for the navigation bar, the title and the search bar
- it contains a scriplet that prints the HTML content received from the servlet controller GetEbaySearchResultsCtrl.java 

The index.jsp is the entry point to the web application, so we need to specify it in the web.xml file as follows:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app version="3.1" xmlns="http://xmlns.jcp.org/xml/ns/javaee" 
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
    xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee 
    http://xmlns.jcp.org/xml/ns/javaee/web-app_3_1.xsd">
    <session-config>
        <session-timeout>
            30
        </session-timeout>
    </session-config>

    <!-- Defining the index.jsp file as the main web application page -->
    <welcome-file-list>
        <welcome-file>index.jsp</welcome-file>
    </welcome-file-list>

</web-app>
``` 