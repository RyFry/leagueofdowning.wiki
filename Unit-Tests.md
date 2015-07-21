##The Unit Tests

The unit tests we have so far are a set of tests that test the RESTful API and the underlying database.
The tests are located in the tests.py file and consists of three tests for each of our three models. In our case, our three models were champions, players, and items. Our test cases called for certain information about a specific model, such as a champion's name or a player's age, regardless of whether the model was listed in a dictionary or separately defined. Each test does in fact return the expected value of a call from a sample data set and each test tests for the expected values in different ways, which strengthens our confidence that we will get the right values when we want certain information.

The unit tests 