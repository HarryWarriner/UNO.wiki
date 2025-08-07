# Computing2 Notes

## Contents
- [Module descriptor and assessment brief](#module-descriptor-and-assessment-brief)
- [Assignment brief](#assignment-brief)
- [Assessment criteria](#assessment-criteria)
- [Submission Requirements](#submission-requirements)
- [Code submission – GitHub Classroom](#code-submission-–-gitHub-classroom)




## Module descriptor

The module focuses on web applications and technologies associated with this. Using computing paradigms such as functional programming and event-driven programming. By the end of the module, a web-app project will have incorporated this and been created. <br>

**Module Submission Deadline: Thursday 26th June 16:00**

## Assignment brief
(I just copied and pasted this section from the handbook.)
<br>
The assignment is to produce a web app for a _"Turn-based" "Board-based" "Game"_  of your choosing. (In quotes, as you can loosely or strictly interpret each of these terms.) <br>

The submission will have a number of separately assed components.

### Game Module - API

You will produce an API specification, i.e. a list of function names and their signatures, for a JavaScript module that represents the state of your game and the operations you can perform on it that advances the game or provides information.

### Game Module - Implementation

You will implement, in Javascript, the module you specified above. Such that your game can be simulated in code, e.g. in the debug console.

### Unit Tests - Specification

For the Game module API you have produced, write a set of unit tests descriptions that specify the expected behaviour of one aspect of your API, e.g. you might pick the win condition, or how the state changes when a move is made.

### Unit Tests - Implementation

Implement in code the unit tests specified above.

### Web Application

Produce a web application that allows a user to interface with your game module.

![submission_map](assets/images/submission_map.png)



### Game Module – API
(Again, I just copied and pasted this from the module handbook)
* **Passing:**
  * Documents an API for a Javascript module.
* **Excellent:**
  * Has a suitable range of functions relevant to the domain at hand. I.e. functions to transition between valid game states and extract relevant information from the state.
  * The functions are documented primarily in terms of their domain rather than their implementation.
  * API is clear to follow and understand.
  * Appropriate function signatures, e.g. parameters, order, and return types.
  * Good use of the tooling (jsdoc)

### Game Module – Implementation
* **Passing:**
  * API is implemented in code as described.
* **Excellent:**
  * Implementation is efficiently coded.
  * Implementation is mostly free of bugs.
  * Functions in the game module are pure functions.
  * Appropriate use of functional patterns, e.g composition, map, filter, reduce, partial application, recursion, etc.
  * Javascript source code passes linter (jslint) without error.

### Unit Tests – Specification
* **Passing:**
  * Define a set of tests relevant to the domain at hand.
* **Excellent:**
  * Define a suitable range of tests that specify for a significant aspect of the game module.
  * Tests are for behaviour rather than implementation.
  * Descriptors for tests are clear for the behaviour they are specifying.

### Unit Tests – Implementation
* **Passing:**
  * Tests are implemented as specified to examine the module under test.
* **Excellent:**
  * Tests are not a re-implementation of the code under test.
  * Tests fail in a way that provides useful context to identify the bug.
  * Test failure modes should be reachable with some particular failing implementation. *"Never trust a test you haven't seen fail."*

### Web Application
* **Passing:**
  * Provides a web browser based user interface for the chosen game.
* **Excellent:**
  * User interface is clean and intuitive.
  * Handles an appropriate range of input or timer events.
  * The interface represents and allows interaction at all reasonably accessible game states.
  * Project separates structural (html), styling (css), and behavioural (javascript) code.
  * The interface references the game module for access to its functions, without implementing game logic itself.
  * Follows accessibility guidelines. (E.g. with attention to semantic markup, keyboard access, contrast and colour-blindness, etc. – Use the audit tools to identify issues)

Components will be marked as:
|  |  |
|---|---|
| **Fail (F)** | if the work does not meet the *Passing Criterion*. |
| **Pass (D)** | if the work meets the *Passing Criterion*, but doesn't qualify for any higher grade. |
| **Good (C)** | if the work meets the *Passing Criterion*, and **some** of the *Excellent criteria.* |
| **Very Good (B)** | if the work meets the *Passing Criterion*, and **most** of the *Excellent Criteria*. |
| **Excellent (A)** | if the work meets the *Passing Criterion*, and **all** of the *Excellent Criteria*. |
| **Exceptional (A٭)** | if the work meets all of the points of the Excellent (A) descriptor and is a level of quality higher than what would usually be expected for Excellent (A) work. |

### Overall Mark

The overall mark will be determined by the component grades in an expected ratio of:
* 1 / 3 – Game Module (API + Implementation)
* 1 / 3 – Unit Tests (Specification + Implementation)
* 1 / 3 – Web Application

Students must achieve a passing grade in every assessment criterion
to be awarded a passing grade for the assessment as a whole.

### Example Submission
The [Example submission – Zombie Siege](https://github.com/fourier-space/zombie-siege) would score Excellent (A) on all assessment criteria.

### Additional Credit
Additional credit on top of the overall mark may be awarded for,
* Providing feedback in peer assessment. **(+2.5%)**
* Peer assessment feedback being useful. **(+2.5%)**
* Good Citizenship – at the discretion of the module leader – for continuous efforts in support of the academic community, e.g. assisting other, answering and asking questions, e.g. on [ed](../Learning_environment/README.md) **(+5%)**

A **5%** penalty may be applied if the submission requirements aren't adhered to and this leads to problems in opening or running the submission for assessment.

## Submission Requirements 
Your submission must also conform to the following:

1. Your coding project must be written in Javascript.
1. Your directory structure must match the provided template. i.e.
    * there is a `web-app` directory at the top level of your repository.
    * This contains a `tests` subdirectory.
1. Any additional packages that you use must be installable from `npm` and must install and run cross-platform (i.e on the examiners' computers). **Speak with me in advance if you are doing anything out of the ordinary here.**
1. Do not upload packages files (i.e. `/node_modules/`) to your repository. The `.gitignore` file will filter these out for you.

Each of these will be automatic if you follow the provided submission template.

## Code submission – GitHub Classroom 
This coursework will be submitted by pushing to a GitHub repository.
The last push to the repository made before the module deadline will be considered.

Github Classroom will be used for you to create this repository.
To access github classroom, you will need to link your to your GitHub account.
Follow the links on [Blackboard](https://bb.imperial.ac.uk/webapps/blackboard/content/listContentEditable.jsp?content_id=_2332182_1&course_id=_31783_1) for the assignment and link your account to your
name then fork your own submission repository.
