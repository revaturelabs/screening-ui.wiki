# TESTING

## Jasmine
All components and services should have a file that ends in ".spec.ts" (Ex. "app.component.spec.ts"), this is the test file for it
## Karma
TO-DO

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
