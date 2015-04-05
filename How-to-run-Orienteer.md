There are several ways to run Orienteer:

1. [Standalone](#Standalone)
2. [On application server](#On application server)
3. [In development mode](#In development mode)

# Standalone

1. Get orienteer-standalone.jar file
  * Either download
  * Or build orienteer-standalone module
2. Run jar file
  * Either execute in a console `java -jar orienteer-standalone.jar`
  * Or double click on a file

# On application server

1. Get orienteer.war file
  * Either download
  * Or build orienteer-war module
2. Deploy file on your application server
  * For most of modern application servers it'll be enough to place file in deployment directory

# In development mode

1. Go to orienteer-core module
2. Run the following command in console `mvn jetty:run`
  * If you made some changes in Orienteer consider running `mvn clean jetty:run` 