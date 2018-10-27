# TESTING
This page will comprise an overview of testing with Jasmine, Karma, and Protractor as well as some project-specific tips. 

## Jasmine
All components and services should have a file that ends in ".spec.ts" (Ex. "app.component.spec.ts"), this is the test file for its component. Each of these has imports to support the running of the tests, a describe function, and a series of it functions inside the describe with expectations. Describes have a string field that should be filled with the component's name and it string fields describe what is being tested. The two of these together should form a cogent English sentence. Expectations determine the terms of the it function, in other words how it succeeds or fails.

`describe("A suite", function() {
  it("contains spec with an expectation", function() {
    expect(true).toBe(true);
  });
});`

[**Jasmine Tutorial**](https://jasmine.github.io/tutorials/your_first_suite)

### Focusing Specs

Focusing specs will make it so that they are the only specs that run. This is useful when writing new specs. You simply put an "f" in front of describe so that only that test will run when executing ng test.
    
Example:
    fdescribe('focused describe', function(){
    it('will run', function(){
      expect(true).toBeTruthy();
    });

### Excluding Specs

You can exclude specs so that they will not run when executing ng test. To do this you just add an "x" before describe.
    
Example:
    xdescribe('focused describe', function(){
    it('will run', function(){
      expect(true).toBeTruthy();
    });

### Declarations, Imports, and Providers

The basic rule of thumb for the declarations, imports, and providers section for configuring the testing module using TestBed is that components go in declarations, modules go in imports, and services go in providers.
    
`Example:`
    `beforeEach(async(() => {`

        `TestBed.configureTestingModule({`

            `declarations: [SkillTypesComponent],`

            `imports: [FormsModule, RouterTestingModule],`

            `providers: [HttpClient, HttpHandler, UrlService, BucketsService, SkillTypesService, AlertsService, SkillTypeBucketService]`
        `})`

            `.compileComponents();`
    `}));`

If you have omitted a service in the providers array you will normally receive an error when running ng test.
    
Example:

`Error: StaticInjectorError[HttpClient]: `

      `StaticInjectorError[HttpClient]: `
        `NullInjectorError: No provider for HttpClient!`
        `at _NullInjector.get (vendor.js?v=mekBM8IVBK72-MIZOVSTJizGi_TD_xK3uhPOCRlEHwg:5665)`
        `at resolveToken (vendor.js?v=mekBM8IVBK72-MIZOVSTJizGi_TD_xK3uhPOCRlEHwg:5953)`
        `at tryResolveToken (vendor.js?v=mekBM8IVBK72-MIZOVSTJizGi_TD_xK3uhPOCRlEHwg:5895)`
        `at StaticInjector.get (vendor.js?v=mekBM8IVBK72-MIZOVSTJizGi_TD_xK3uhPOCRlEHwg:5766)`
        `at resolveToken (vendor.js?v=mekBM8IVBK72-MIZOVSTJizGi_TD_xK3uhPOCRlEHwg:5953)`
        `at tryResolveToken (vendor.js?v=mekBM8IVBK72-MIZOVSTJizGi_TD_xK3uhPOCRlEHwg:5895)`
        `at StaticInjector.get (vendor.js?v=mekBM8IVBK72-MIZOVSTJizGi_TD_xK3uhPOCRlEHwg:5766)`
        `at resolveNgModuleDep (vendor.js?v=mekBM8IVBK72-MIZOVSTJizGi_TD_xK3uhPOCRlEHwg:15328)`
        `at _createClass (vendor.js?v=mekBM8IVBK72-MIZOVSTJizGi_TD_xK3uhPOCRlEHwg:15373)`
        `at _createProviderInstance (vendor.js?v=mekBM8IVBK72-MIZOVSTJizGi_TD_xK3uhPOCRlEHwg:15339)`

The most likely fix for the above example is adding HttpClient to the providers array. You will also need to add an import statement for HttpClient.

### RouterTestingModule

The RouterTestingModule sets up the router to be used for testing. If you have a test that is failing due to routing, you will want to ensure that this module is imported and listed in the imports array. This is not to say importing RouterTestingModule fixes all routing errors, however it seemed to fix a lot of them. More information can be found at https://angular.io/api/router/testing/RouterTestingModule#description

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

If testing is aborted due to an error and you're certain it's not due to any of your code changes, check your dependencies and make sure they're downloaded.

[Jasmine & Karma Tutorial](https://codecraft.tv/courses/angular/unit-testing/jasmine-and-karma/)

## Protractor

Protractor's official documentation can be found at: https://www.protractortest.org/#/

It is highly suggested that anyone new to Protractor familiarize themselves with using locators at:
    https://www.protractortest.org/#/locators

### By.id Versus By.css

Using #id's to identify elements on a page is much more resilient than using css whenever possible.

Example:
    `element(by.id('tracks-tab')).click();`
    `over `
    `element.all(by.css('li')).get(1).click();`

When using by.css you run the risk that any change to the order of a collection of elements on a page will break your test.

### Default Timeout Interval

For Protractor, the default timeout interval is 30 seconds.  If the combination of testing and wait times eclipses 30 seconds you will receive a timeout error. 

To increase this default timeout interval you need to open the protractor.conf file located at:
    screening-ui/e2e/protractor.conf -> change the assigned value for `defaultTimeoutInterval`

To insert time intervals between live events or actions during Protractor testing you can use:
     `browser.driver.sleep(5000); //Pauses browser for 5 seconds`

### Finding Sub-Elements of Modals

When a modal is visible in the browser you must use either use an #id to identify an html element, or chain element functions together.

Example:
    `element(by.css('.modal')).element(by.tagName('input'));`

### Writing to Input Fields

To write to an input field using Protractor you can use the sendKeys() method. 

Example:
    `element(by.id('title')).sendKeys('Track Naming Skills');`

### Code Coverage

To create the code coverage file (lcov.info) needed by SonarQube, run this command: 
        `ng test --code-coverage`

You can find the lcov.info file at:
    screening-ui/coverage/lcov.info
    
After running `ng test --code-coverage` you can view the coverage results in a browser by opening the index.html file located at:
    screening-ui/coverage/index.html