Jenkins manages continuous integration. It test, build, and cleans packages the code from the server side of the project.
Jenkins will also send Slack notifications every time a build has started and notify the team of build status Failure/Success. 
Jenkins has a Web Hook that will begin the pipeline process every time a push is made to respective branches (Captain, Dev, and Master).
Once the tests and the build is successful it then sends to SonarCloud for quality gate.

