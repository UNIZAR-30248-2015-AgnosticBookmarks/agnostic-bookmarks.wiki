This sections explains how to create new tests and execute them.

## Testing the backend

The tests for the backend are written using Jasmine 1.3 with jasmine-node plugin. All these tests are stored under the `test` folder, and its name must end with 'Spec' for Jasmine to execute them. To run the tests, go to the root of the project and execute `npm test`. This command will run the tests and generate code coverage reports under the folder `coverage`.