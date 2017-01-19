# Notes on September 20, 2016

Notes on efforts to build and test CiteServlet2 on a clean machine.

## Machine

- MacBook Air.
- OS X 10.11.6
- Java 1.8.0_101
- Apache Tomcat/7.0.70. (Built from Homebrew.) (replicating this, ran `brew install tomcat`)
- Gradle 3.1
- Groovy 2.4.7
- Apache Jena Fuseki 2.4.0

## Repos

Clean checkouts of:

- citearchitecture/cite-archive-manager
- citearchitecture/cite_test_ttl
- citearchitecture/cs2

## Cite Archive Manager

- Configuration file.
- There is no "all" task. "ttl" task builds three ttl files.
- Did `gradle ctsttl`, `gradle ccttl`, `gradle imgttl`.

## CS2 Fuseki

- `gradle configure`. Failed. Had to restore the line: `import org.apache.tools.ant.filters.*`
- Set env variable FUSEKI_BASE.
- `gradle farmRun` at root of CS2 doesn't start fuseki.
- Initially forgot to reload config to get FUSEKI_BASE.
- You have to run, e.g. `cs2/sparqlcts gradle farmIntegrationTest` to set up DB structure.
- Builds for cts.ttl and collections.ttl loaded with no problem.
- Had to `cat collections.ttl citeimg.ttl > img.ttl` to get that to load.

## Testing

- SparqlCTS: Failed
	- Fixed gretty:initparameters in build.gradle. **Turns out this was not necessary for testing; see below.**
	- Had to force quit java tasks in Activity Monitor, since subsequent attempts claim "Address already in use."
	- Remembered that `gradle --stop` will do this. Also how to [disable the daemon](https://docs.gradle.org/current/userguide/gradle_daemon.html#sec:disabling_the_daemon).
	- Remembered that cts test data goes in the ctsTest db.
	- Loaded cts.ttl into ctsTest db.
	- `gradle clean; gradle farmIntegrationTest` passed all tests.

- SparqlCC: Passed all tests

- SparqlImg: Passed all tests

## Testing in from Gradle Task

### SparqlCTS

- Start from a `gradle farmRun`.
- Had forgotten to create `cs2/sparqlcts/src/main/webapp/invs` and copy a TextInventory there as `inventory.xml`. Did that.
- From `http://localhost:8080/sparqlcts/` followed the webforms:
	- GetCapabilities worked.
	- Default values in web-form for GetPassagePlus points to text not in test-data. Currently these are hard-coded in the `home` file. Replace with init-param?
	- Using the links provided by the stylesheet on GetCapabilities, was able to browse texts.

### SparqlCC

- Forgot to add `invs` directory and put a `collections.xml` into it.
- `GetCapabilities` evidently not working with its stylesheet. It is returning data.
	- Will test on development machine.
	- **Fixed**.
- `GetObjectPlus` works, from web-form.
- All other requests work from web-form.

### SparqlImg

- All requests work with default values from web-form.

## Standalone Fuseki

- Started with `./fuseki-server --conf ~/Desktop/cs2/fuseki/fusekibase/config.ttl`
- Seems to work.

## Building WARs


### CTS

- Edited the init-param entry in web.xml to point to DB.
- Did `gradle clean; gradle war`.
- Renamed result to `cts.war'.
- Deployed using Tomcat Manager UI.
- Homepage loaded at `localhost:8080/cts`
- GetCapabilities worked.
- Nothing else did.
	- Fuseki is now at :3030, not :8080.
	- But also, web.xml needed to be fixed. What are 'initparameters' for Gretty need to be `<context-param>`s as direct children of `<web-app>` in web.xml.
- That done, the .war build, depoyed, and ran correctly, including the TextCitation Tool.

### CC

- Edited the web.xml based on lessons learned above.
- `gradle clean; gradle war`
- Renamed WAR to `cc.war`. Deployed with Tomcat Manager GUI.
- Works.

### IMG

- Edited web.xml based on lessons learned above.
- `gradle clean; gradle war`
- Renamed WAR to `img.war`. Deployed with Tomcat Manager GUI.
- Works.





