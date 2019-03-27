The servlet controller respondes to HTTP-GET requests made by the search box form in index.jsp:

```html
<form class="search-form" method="GET" action="getEbaySearchResults" style="margin:auto; max-width:600px">
    <input type="text" autocomplete="off" placeholder="Search.." name="search">
    <button type="submit"><i class="fa fa-search"></i></button>
</form>
```

The action attribute specifies the URL mapped to the servlet controller in order for the correct servlet, in this case GetEbaySearchResultsCtrl.java, to receive the appropriate requests. The servlet-URL mapping is done in the web.xml file:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app version="3.1" xmlns="http://xmlns.jcp.org/xml/ns/javaee" 
     xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" 
     xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee 
     http://xmlns.jcp.org/xml/ns/javaee/web-app_3_1.xsd">
    
    <!-- configure a servlet name for the servlet controller -->
    <servlet>
        <servlet-name>GetEbaySearchResultsCtrl</servlet-name>
        <servlet-class>com.ua.merchfinder.controllers.GetEbaySearchResultsCtrl</servlet-class>
    </servlet>

    <!-- Mapping of the servlet by name to the desired url pattern -->
    <servlet-mapping>
        <servlet-name>GetEbaySearchResultsCtrl</servlet-name>
        <url-pattern>/getEbaySearchResults</url-pattern>
    </servlet-mapping>

    <session-config>
        <session-timeout>
            30
        </session-timeout>
    </session-config>

    <welcome-file-list>
        <welcome-file>index.jsp</welcome-file>
    </welcome-file-list>
</web-app>
```