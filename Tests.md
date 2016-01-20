This sections explains how to create new tests and execute them.

## Testing the backend

The tests for the backend are written using Jasmine 1.3 with jasmine-node plugin. All these tests are stored under the `test` folder, and its name must end with 'Spec' for Jasmine to execute them. To run the tests, go to the root of the project and execute `npm run test:backend`. This command will run the tests and generate code coverage reports under the folder `coverage/backend`.

## Testing the frontend
The tests for the frontend are written using Jasmine 1.3 with karma-jasmine plugin and launched with karma. All these tests are stored under the `public/test` folder, and its name must end with 'Spec' for Jasmine to execute them. To run the tests, go to the root of the project and execute `npm run test:frontend`. This command will run the tests and generate code coverage reports under the folder `coverage/frontend`.

## Testing everything
In order to run all the tests and unify coverage reports, run `npm test`. Coverage report will be generated un de `coverage` folder.