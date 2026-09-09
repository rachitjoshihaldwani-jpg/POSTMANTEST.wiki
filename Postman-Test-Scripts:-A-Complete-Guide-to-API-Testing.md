
API testing is an important part of modern software development. Before an application is released, developers and testers need to make sure that its APIs return the expected data and behave correctly under different conditions.

Postman Test Scripts make this process easier by allowing you to write JavaScript-based checks that run after an API request receives a response.

In this guide, we'll explore what Postman test scripts are, where they can be added, how to create them, and how functions such as pm.test() and pm.expect() can be used to validate API responses.

**What Are Postman Test Scripts?**

[Postman Test Scripts](https://www.tpointtech.com/postman-test-scripts) are JavaScript snippets that execute after an API request has received its response.

They can be used to check whether the response meets specific expectations. For example, you can verify:

HTTP status codes
Response data
Response headers
JSON properties
Error conditions
Environment variables
API behavior

This allows API testing to become more systematic instead of relying only on manually inspecting responses.

**Why Are Test Scripts Important?**

Imagine an API should return a 200 OK response whenever a request succeeds.

Instead of manually checking the status code every time, you can write a test:

pm.test("Response status is 200", function () {
    pm.response.to.have.status(200);
});

Postman will execute this test after the request finishes and report whether it passed or failed.

This becomes particularly useful when testing multiple API endpoints or running collections repeatedly.

**Where Can Postman Test Scripts Be Added?**

Postman allows tests to be associated with different levels of an API collection:

Request level
Folder level
Collection level

This gives testers flexibility in organizing their testing logic. A test that applies only to one endpoint can be attached to that request, while common testing logic can be organized at a broader level.

**How to Create a Test Script in Postman**

A basic workflow is:

Open Postman.
Create or select an API request.
Enter the request URL and required parameters.
Open the Tests section.
Write your JavaScript test.
Click Send.
Review the test results.

For example:

console.log("API test is running");

After sending the request, you can inspect the Postman Console to see the message.

Using pm.test()

The pm.test() function is one of the most commonly used functions for writing Postman tests.

A simple example is:

pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

The first argument gives the test a readable name. The second argument contains the test logic.

If the condition succeeds, Postman marks the test as passed. If it fails, the test is reported as failed.

Using descriptive test names makes test results easier to understand.

**Testing Different Status Codes**

You can test different HTTP status codes according to the expected behavior of your API.

For example:

pm.test("Request was successful", function () {
    pm.response.to.have.status(200);
});

For an endpoint expected to return 404:

pm.test("Resource was not found", function () {
    pm.response.to.have.status(404);
});

The expected status code should always match the API's intended behavior.

Using pm.expect()

The pm.expect() function provides an assertion style that can make tests easier to read.

For example:

pm.test("Status code is correct", function () {
    pm.expect(pm.response.code).to.equal(200);
});

Here:

pm.response.code retrieves the HTTP response status.
to.equal(200) checks whether it matches the expected value.

You can also use assertions to examine data returned by an API.

**Testing JSON Response Data**

Suppose an API returns JSON similar to:

{
    "name": "Alex",
    "course": "JavaScript",
    "active": true
}

You can parse the response and test individual properties:

const data = pm.response.json();

pm.test("User name is available", function () {
    pm.expect(data.name).to.exist;
});

pm.test("Course is JavaScript", function () {
    pm.expect(data.course).to.equal("JavaScript");
});

This allows your tests to verify not just whether an API responds, but whether it responds with the expected information.

Checking Response Headers

Headers can also be tested.

For example:

pm.test("Content-Type header exists", function () {
    pm.expect(
        pm.response.headers.get("Content-Type")
    ).to.exist;
});

This can help verify that the API is returning the expected type of content.

For JSON APIs, you may want to check whether the response's content type indicates JSON.

Using Environment Variables in Test Scripts

Postman environments are useful when the same collection needs to work with different configurations, such as development, testing, and production environments.

A test script can create or update an environment variable.

For example:

pm.environment.set("statusMessage", "Success");

The variable can then be referenced elsewhere in the collection.

You can retrieve it using:

pm.environment.get("statusMessage");

This makes it possible to pass information between requests and maintain reusable API-testing workflows.

Extracting Data From an API Response

One practical use of test scripts is extracting a value from one response and saving it for a later request.

For example, suppose the response contains:

{
    "token": "abc123"
}

You could write:

const responseData = pm.response.json();

pm.environment.set(
    "authToken",
    responseData.token
);

The saved variable can then be used in another request.

This is particularly useful when one API request depends on information generated by an earlier request.

**Using Response Assertions**

Postman provides several ways to create response assertions.

For example:

pm.test("Response is successful", function () {
    pm.expect(pm.response.code).to.be.oneOf([200, 201]);
});

This allows the test to accept more than one valid status code.

You can also test whether an error condition is absent:

pm.test("Response does not contain an error", function () {
    const responseData = pm.response.json();

    pm.expect(responseData.error).to.not.exist;
});

**Checking Boolean Conditions**

Tests ultimately evaluate whether their conditions pass or fail.

For example:

pm.test("User is active", function () {
    const data = pm.response.json();

    pm.expect(data.active).to.equal(true);
});

If active is true, the test passes. If it is false, the test fails.

**Test Results in Postman**

After sending a request containing test scripts, Postman provides test results in the response area.

The results indicate which tests passed and which ones failed. This gives developers and testers immediate feedback about whether the API behaved as expected.

For example, you might have:

✓ Status code is 200
✓ Response contains user name
✓ Content-Type header exists

If a condition isn't satisfied, Postman reports the corresponding test as failed.

**A Practical Example**

Suppose you are testing a user API that should return a successful response containing a user's name.

You could write:

pm.test("Status code is 200", function () {
    pm.response.to.have.status(200);
});

const data = pm.response.json();

pm.test("User name exists", function () {
    pm.expect(data.name).to.exist;
});

pm.test("User is active", function () {
    pm.expect(data.active).to.equal(true);
});

This small script performs three checks:

The API returns HTTP 200.
The response contains a name.
The user is marked as active.

This approach makes API verification more reliable and repeatable.

Best Practices for Postman Test Scripts

When writing Postman tests, keep the following practices in mind:

**Use Descriptive Test Names**

Prefer:

pm.test("Response status is 200", function () {
    // test
});

over vague names such as:

pm.test("Test 1", function () {
    // test
});

Clear names make failed tests easier to troubleshoot.

**Test Important Behavior**

Don't test every tiny detail unnecessarily. Focus on values and behaviors that are important to the API contract.

**Keep Tests Readable**

Break complicated checks into smaller tests where possible.

**Reuse Environment Variables**

Use variables for URLs, authentication values, IDs, and environment-specific settings when appropriate.

Validate Both Success and Error Responses

A reliable API should handle both expected successful requests and invalid requests correctly.

**Common Uses of Postman Test Scripts**

Postman test scripts can support many API-testing tasks, including:

Automated response validation
Status-code verification
JSON data validation
Header testing
Authentication testing
Error-response verification
Saving values for subsequent requests
Regression testing
Debugging API behavior

These capabilities make test scripts useful for both manual API testing and repeatable test workflows.

**Conclusion**

Postman Test Scripts allow developers and testers to automate checks against API responses using JavaScript.

With functions such as pm.test() and pm.expect(), you can verify status codes, response data, headers, environment values, and other API behavior.

The biggest advantage is consistency: instead of manually checking the same response details after every request, you can let Postman perform those checks automatically.

Once you understand test scripts, useful next topics include Postman pre-request scripts, variables, assertions, collections, authentication, and API automation