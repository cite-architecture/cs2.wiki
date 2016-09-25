# Notes on Settings and Customizations for CS2

To deploy the components of CS2, there are some settings and variables, scattered across a number of locations, that you need to know about. There are also some that you might *think* are important, but aren't.

## `build.gradle`

For each project: sparqlcts, sparqlcc, and sparqlimg, there is a `build.gradle` file. These should *not* have to be touched when building a `.war` for deployment under Tomcat (*vel sim.*).

## `[subproject]/src/main/webapp/WEB-INF/web.xml`

This is where you set some important parameters for running the services. The important ones are at the top, in `<context-param>` elements, which are direct children of `<web-app>`. The most important of these is the address of the Sparql endpoint hosting data for that service. *E.g.*:

~~~
  <context-param>
      	  <param-name>tripleserver</param-name>
      	  <param-value>http://localhost:3030/img/query</param-value>
  </context-param>
~~~

## `[sparqlcc|sparqlimg]/src/main/webapp/cite-ui/` and `sparqlcts/src/main/webapp/cts-ui`

The XSLT and CSS stylesheets that determine the human-readable appearance of web-results for each service live here.

For SparqlCC and SparqlImg, the file `…/cite-ui/xslt/cite_variables.xslt` has some variable values you might need to edit:

The CITE Collection Service and CITE Image Extension Service, at least in their human-readable online presence, link back and forth, so each service needs to know about the others.

## `[subproject]/src/main/webapp/home`

For each service, the `home` file is the default landing page, with query forms for easy access to various CITE/CTS requests. These are pre-loaded with default URNs. It is likely that the default URNs will not match the data in your service, so you might want to edit those default URNs.