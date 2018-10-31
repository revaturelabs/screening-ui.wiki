# How it's Supposed to Work
Here we describe the flow the user experience currently has and discuss what else needs to be added in the next iteration. Currently the application only supports the admin user experience which is split up into two parts, the screening of a candidate, and modification of screening utilities. Additionally we have tried to specify which segments of the application are relevant for a given feature. 

**Candidate Screening**:
1. Screener is presented with a list of upcoming scheduled screenings. Clicking on a candidate will cause a modal to appear, prompting the screener to begin the interview. The functionality for this page is defined in **candidate-screening-list** in **components**.
![](https://github.com/revaturelabs/screening-ui/blob/1807-images/LandingPage.PNG)

2. The screener is taken to the introduction page where the candidate being screened gives an introductory statement to the screener. This page has three main features as a minimum viable product. First, some information about the candidate is displayed to the screener. Second, there is a text box in which the screener can record the candidates intro statement. Lastly, the screener is able to report a soft-skills violation by clicking the 'Report Violation' button; **note** the report violation option should be available to screener throughout the rest of the interview process. The functionality for this page is split between two components. The introduction page itself is defined in **introduction** within **components**. Additionally the feature that allows for reporting of a soft-skills violation is defined in **violation-flag** in components, reference in the introductions html template as **app-violation-flag**.
![](https://github.com/revaturelabs/screening-ui/blob/1807-images/IntroPage.PNG)
3. Clicking the 'Begin Questions' button takes the screener to the questionnaire page. They are presented with an array of tabs each showing the various categories (aka buckets) relevant to that candidates skill track. Clicking a tab should populate the question bank below with the questions relevant to that particular category. Clicking a particular question in the bank exposes a modal that provides sample answers, as well as allows the screener to score the candidates answer to that question. **Note:** currently the modal appears but does not inject the functionality for scoring a question. The functionality for this page is defined in **questions-table** within **components**, with the modals desired functionality being defined in **answer** within **components** (the modals functionality should be good to go, currently the modal itself is not being injected with the 'AnswerComponent'. Once again, the report violation feature is available, and is implemented in the same manner as the introduction page. 
![](https://github.com/revaturelabs/screening-ui/blob/1807-images/QuestionsPage.PNG)
4. Continuing through the screening brings us to a soft skills evaluation page. Here the screener is able to provide some feedback regarding the candidates soft skills and interpersonal interactions. They can specify a general 'pass/fail' as they see fit, while reviewing the candidates current violations (populated at the top of the page). 
![](https://github.com/revaturelabs/screening-ui/blob/1807-images/SoftSkillsPage.PNG)
5. Upon conclusion of the interview, the screener will be given a text summary of the candidates performance which they can copy/paste into other relevant documents. It seems that the desired structure for this output was supposed to contain the following. 
* A pass fail for soft-skills, determined by the screener.
* An overall score calculated from the weights assigned to each category.
* A breakdown of the candidates score from each category.   
![](https://github.com/revaturelabs/screening-ui/blob/1807-images/SummaryPage.PNG)
Additionally it seemed at this stage originally a breakdown chart was desired, however this feature was deprecated in the upgrade from Angular 2 to Angular 6. The relevant features for this page are **final-report** and **pass-fail** in **components**, with the calculation of the final breakdown being done in *scoresToBucket.util** in **util**. Note: this final calculation should really be done on the server side and sent to the client, but scoresToBucket can still be referenced for the scoring algorithm itself. 

**Settings UI:**
Clicking the settings tab in the nav-bar brings the user to a page of a few tabs. When user clicks on the ‘Tracks’ tab, they will be taken to the Tracks page. At the tracks page, users can edit, create, delete tracks. 

![](https://github.com/revaturelabs/screening-ui/blob/1808-images/track.jpg)

Note: The tracks are sorted according to active/inactive and by alphabetical order. 

The sliders control the status of active/inactive for the track. Active tracks are sorted to be on top while inactive tracks are moved to the bottom. The tracks are sorted in alphabetical order, whether they are inactive or active. 

ex. Change Soft Skill track from ‘active’ to ‘inactive’. The tracks will remain in alphabetical order when being changed from active to inactive and vice versa.


Users now have the ability to edit Tracks. When a user goes to edit a track, a modal window is displayed. Within the modal, users can change the name of the track and/or edit the categories of that track. 

![](https://github.com/revaturelabs/screening-ui/blob/1808-images/modal.jpg)

Users can put a percentage on the categories for the candidate they’ve screened. The percentage indicates the weight of the topic the candidate was asked. The percentages must add up to be 100%. If the percentage is not 100%, a message will pop up prompting the user to make it so. The User will not be able to submit the percentage if the percentage is not 100%. Additionally, the input for the percentages are set to be within 0 and 100. If the user attempts to put a percentage less than 0, it will automatically be put to 0, if the percentage is put above 100, it will be put to 100. 

Upon hitting the ‘x’ next to the category, users can remove a category. The removed category will return to the pool of ‘All Categories’. Lastly, User can delete a track by hitting the trash-can icon 



------------------------------------------------------------------------

(Please someone check the following lines at the bottom)


As was said previously, this app is only currently supporting admin functionality. In the full application with both screeners and administrators, a basic screener should not have access to this page. To dig into the structure of how user roles are currently handled and (partially) implemented, refer to **app.routes** in root and **userRoles** in **entities** as these seem to be the only relevant files. 
Currently the available tabs on this page are **Categories**, **Tracks**, and **Candidates**. The admin can add to any of these three groups, as well as add questions (accessed by clicking on a particular category). Additionally an admin can specify which questions, categories, and tracks are currently active in the screening bank. The base page that holds these three tabs is **screening-config** in components, with the tabs themselves getting functionality injected from the **skillType-Buckets**, **skill-types**, and **candidate** components respectively. It is these components that handle the populating of each table, and modification of any data.
To understand what specifically can be modified for each entity it should be enough to run the web-app, experiment with the current interface, and specify what functionality should be retained. This feature should probably be redone almost entirely for any of the tabs, as the current logic for some of the data modification features was producing a lot bugs and could likely be simplified.

For more details take a look at [Entities](https://github.com/revaturelabs/screening-ui/wiki/Entities) to see what objects we use to obtain this functionality.