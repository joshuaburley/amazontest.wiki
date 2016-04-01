## Blog Entry - My Journey

This is my journey in creating this Automated Test Framework for www.amazon.com. Enjoy!

### 2016-03-31

Today, I reviewed information on how to create a good testing framework and started on my Test Automation diagram. Reviewed the following Automation Testing articles:

#### Automated UI Testing Done Right - Mehdi Khalili

Links:
* 2013 Website (with slides): [Mehdi Khalili Website Blog](http://www.mehdi-khalili.com/presentations/automated-ui-testing-done-right-at-dddsydney/)
* 2013 Blog Entry: [Maintainable Automated UI Tests](http://code.tutsplus.com/articles/maintainable-automated-ui-tests--net-35089) 
* 2012 Video: [Mehdi Khalili: ‘Automated UI Testing Done Right with Selenium’](http://tv.ssw.com/3444/ddd-sydney-2012-mehdi-khalili-automated-ui-testing-done-right)

I listened to the video talk and reviewed the blog/slides. Notes from the slides are below.

* Test code is code and you have to care about your tests as much as you care about your code
* Common mistakes:
  1. Duplicated logic
  1. Duplicated selectors
  1. Making the code procedural
  1. Magic strings = broken tests
* Three steps: 
  1. Dry (do not repeat yourself) your tests using Page Objects (one page per page object) 
    * one Page Object per page under test
    * a link on the page becomes a method on the Page Object; clicking the link calls a method on the Page Object
    * a text box on the page becomes a string property on the Page Object; filling a text box on the page turns into setting a string property on the Page Object
    * a checkbox on the page becomes a bool property on the Page Object
    * Any action on the page becomes a method on the Page Object ...and you will get another Page Object as the return value of the method
  1. Use Page Components (compose your Page Objects into smaller pieces)
    * do not write BIG and COMPLEX page objects, use Page Components to break down your Page Objects
    * use Page Components for menus, panels, rows in grids, modal pop-ups
  1. Strongly typed Page Object
    * Use view models in your code
    * Use view models in your tests
  1. Tests are Living Documentation (unofficial step 4)
    * write your UI tests based on acceptance criteria
    * use a BDD framework to implement your acceptance criteria (making it living documentation)
    * use the test results as a progress report (support for manual testing so they do not test what you tested)
* Apply the Single Responsibility Principle to your code (in steps 1-3!)
* Some tips!
  1. Do not use Thread.Sleep
    * use implicit waits to wait just a little longer
    * use explicit waits to wait longer for specific elements to load
    * use Javascript to wait for a AJAX call to finish
  1. choose the right selectors
    * do not be fuzzy with your selectors
    * do not rely on the structure of your page
    * do not rely on the surrounding elements
    * be explicit in your code... add id on your elements to support your tests
    * target your elements directly (when possible)
  1. only one test per action
    * only one test per workflow test
    * do one test per page/action then do one test for entire flow
    * do NOT setup your required state through UI, instead setup your data through code and navigate to the page under test directly and use strongly typed actions for that
  1. design by interface (when you need it)
    * create interface for your Page Objects and use the interface in your test scripts
    * use one test script for all page variations
  1. apply YAGNI (You're not going to need it) - only code what you need (extreme programming principle)
  1. run and maintain your tests
    * run test frequently
    * fix test right away when broken
    * tests you do not run = broken tests
    * tests you do not fix = ignored tests

#### Acceptance Test Driven Development of an MVC web application using SpecFlow and Selenium WebDriver - Radical Geek

Link: [Acceptance Test Driven Development of an MVC web application using SpecFlow and Selenium WebDriver](http://www.radicalgeek.co.uk/Post/14/acceptance-test-driven-development-of-an-mvc-web-application-using-specflow-and-selenium-webdriver#sthash.LXxheS9k.dpuf)

Started to review this article as it seemed to outline a BDD/TDD approach, but the author uses the .NET tech stack. This is fine, but I am using Java/TestNG and wanted to create my MVC from scratch. I captured a couple of good notes before moving onto the next article.

1. Good explanation of the Gherkin terms... 
  # "And for a developer it is easy to test as each statement fits nicely in to the well-known arrange, act, assert paradigm. So “Given” represents the state before the test. “When” represents the action we want to take and “Then” is where we validate the expected state after the test."
1. From the unit test level, the author thought the following was important:
  * "The important things to test in a MVC application are:
    1. Custom Validators
    1. Custom Model binders
    1. Custom View Engines
    1. Custom Attributes
    1. Custom Routes
    1. Controller Logic (that the correct view is returned under the correct conditions)
    1. Integration points (DB calls, Service calls, and use of 3rd Party APIs)
    1. Anything else you customize Your business logic
    1. Don’t put your business logic in the controllers, put it in a separate layer, and unit test it there. And use models as data objects, and map them to ViewModels before rendering them."

#### Selenium Automation Framework Example - Selenium Easy Website

Link: [Selenium Automation Framework Example](http://www.seleniumeasy.com/selenium-tutorials/selenium-automation-framework-example)

This article will provide a framework for setting up my environment.


### 2016-03-29

I wanted to create a automated test suite using selenium for quite some time. Today, I started.

I am interested in master the skills necessary for architecting a test framework using an Object Oriented Programming Model-View-Controller framework. I used IDEA InteliJ as my IDE as this is what I recently used in my last company. I chose Java as my script language. I have some familiarity with it and it should be easy enough to use it for my test cases. Practice in this language also allows me to add it confidently to my resume as a solid programming language.

Here are the steps I took today:
* Created a KanbanFlow project, created tasks, and started charting my time using the Pomodoro technique
* Created a Mindmap Test Plan of the high-level Amazon navigation UI features (e.g. www.amazon.com)
* Updated my profile information in GitHub
* Added the "amazontest" repository (joshuaburley/amazontest)
* Created a Readme.md file in GitHub
* On my local computer, I pulled down the repository into a local branch
* Created a git_help.txt file (updated name) in a docs folder
* Spent a little time understanding how git worked (I was familiar with this from my last company)
* Added/committed the changes I made and uploaded them to my GitHub amazontest repository
* Checked the files on GitHub
* Found that my name/email was not recognized by GitHub for the content I was uploading
* Changed this in my local config
* Removed and recreated the GitHub "amazontest" repository
* Due to the extra RTF markup in my git_help file, I installed TextMate as a syntax sensatitive text editor
* Encountered issues with being able to load existing files. I didn't want to debug the issue, I uninstalled it in favor of installing an IDE
* Installed IntelliJ IDEA Community Edition (I used the commercial version at my prior company)
* Accepted most of the default configuration settings
* Imported my "amazontest" project
* Created a Java project in order to verify I had Java installed (this was kind of a dry run using Java again)
* Installed the Java SDK (jdk-8u77-macosx-x64) (this was missing from my computer)
* Finished creating the Java Project (HelloWorld) in IntelliJ IDEA ([very helpful post](https://www.jetbrains.com/help/idea/2016.1/creating-and-running-your-first-java-application.html) on the JetBrains website)
* Closed the HelloWorld Java project in IDEA
* Searched for a blog article for creating a Java MVC automation test framework