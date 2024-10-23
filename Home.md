Welcome to the k6-junit-integration wiki!

Key Learnings:

* Name: Method/Url_Path?QueryString
* Data pools are different
* The Simplest test is a test for one API endpoint only
* The response time should be split by the response status
* A good structure uses:
  * API calls from k6 scripts
  * Test Data from JSON files
  * expected results from JUnit tests
* JUnit is an excellent framework for making integration with Allure TestOps and other test report systems