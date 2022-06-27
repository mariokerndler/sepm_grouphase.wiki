**Test plan**
The test plan describes the strategy to ensure that the developed software system is error-free and meets the requirements. In particular, in the test plan should be recorded, which elements of the software system are to be tested at which times in the development process (test scope) and how organizationally the results of a test run should be dealt with (test responsibilities). In addition, the test plan should describe how different test levels are used in testing:
- **Unit Tests:** These are tests at the deepest level. Test items are individual classes or modules.
- **Integration Tests:** Integration tests test the cooperation of several of each other dependent components of the system.
- **System Test:** In a system test, the entire system is tested against all of the requirements. This happens either manually or automatically.


**Manual system tests**
This document presents a tabular listing of all manual system tests. The following properties should be listed for each test case:
- Test case number
- Type of test case:
1. normal case (NC)
2. error case (EC)
3. special case (SC)
- short description
- preconditions
- inputs
- Expected result (program output/state)

**Test protocols and test reports**
A test protocol must be created for each manual test during the test run. That test log contains the following information:
- Tester's name
- Date and Time
- duration of the test run
- Revision number (commit number) or version number of the tested systems

The test report contains a summary of the test protocol. It contains basic metrics, including:
- Total number of test cases
- Executed test cases
- Passed or failed test cases
- Error noted in the test log

These errors are subjected to an error analysis:
- Determining the error: Is it really an actual error in the software or is it a faulty test case, incorrect test execution, etc.
- Is the error already known from previous tests?
- Error classification:
Class 1: Incorrect specification
Class 2: System crash
Class 3: Essential functionality is faulty
Class 4: Functional deviation or limitation
Class 5: Minor deviation
Class 6: Flaws
- Prioritization:
Stage 1: Immediate fix
Stage 2: Fix in next version
Stage 3: Correction is made on occasion
Stage 4: Correction planning is still open

Based on the error analysis, the result of the test run is finally included in the report recorded, which contains the following:
- How is the condition of the software to be assessed?
- What consequences are drawn from the current state, including: how can mistakes be avoided in the future, how can the development process be improved?