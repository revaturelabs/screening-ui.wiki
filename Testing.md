# TESTING
This page will comprise a very broad overview of testing with Jasmine and Karma with some minor, project-specific tips. The worst of these issues shouldn't be there as of my most recent additions, but if it is, I have detailed how to address it tothebest of my knowledge. God speed.

## Jasmine
All components and services should have a file that ends in ".spec.ts" (Ex. "app.component.spec.ts"), this is the test file for its component. Each of these has imports to support the running of the tests, a describe function, and a series of it functions inside the describe with expectations. Describes have a string field that should be filled with the component's name and it string fields describe what is being tested. The two of these together should form a cogent English sentence. Expectations determine the terms of the it function, in other words how it succeeds or fails.

`describe("A suite", function() {
  it("contains spec with an expectation", function() {
    expect(true).toBe(true);
  });
});`

## Karma
Karma is a means of running all Jasmine tests through a console and displaying the results in a browser on an easily readable HTML page.

![It looks something like this.](http://www.roblouie.com/wp-content/uploads/2017/03/Screen-Shot-2017-03-09-at-11.10.25-PM-1024x342.png)

Once you cd into the correct folder and install karma, entering `ng test` or `npm test` should begin running the test files. This will take some time.

### Tips from the garbage bin
The following are things that you might need to look out for:

* Remaining Jasmine tests
  * Any spec files with more than 2 tests (more than 2 ‘it’s) will have some functional coverage.
  * Those with just “should create” will need to be refactored.
* Test documentation 
  * jasmine is broadly self-documenting, so might not need
* Unused test clean-up
  * After running Karma, any pending (yellow) tests should be reviewed


Though this should have been addressed as of my last PR, if Karma testing stops due to an error, look for the following text at the given lines in these two files. Comment out or outright delete the text at:
* src/app/caliber.test.module.ts:
  * Line 54: "import { NgbModalStack } from '@ng-bootstrap/ng-bootstrap/modal/modal-stack';"
  * Line 104: "NgbModalStack," (just this text, **not the entire line**)
* src/app/components/questions-table/questions-table.component.spec.ts:
  * Line 11: "import { NgbModalStack } from '@ng-bootstrap/ng-bootstrap/modal/modal-stack';"
  * Line 12: "import { NgbModalBackdrop } from '@ng-bootstrap/ng-bootstrap/modal/modal-backdrop';"
  * Line 14: "import { NgbModalWindow } from '@ng-bootstrap/ng-bootstrap/modal/modal-window';"
  * Line 60: "NgbModalBackdrop, NgbModalWindow," (just this text, **not the entire line**)
  * Line 63: "NgbModalStack," ("")
  * Line 69: "NgbModalBackdrop, NgbModalWindow," ("")

If testing is aborted due to an error and you're certain it's not due to any of your code changes, check your dependancies and make sure they're downloaded.
