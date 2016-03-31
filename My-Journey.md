## Blog Entry - My Journey

This is my journey in creating this Automated Test Framework for www.amazon.com. Enjoy!

### 2016-03-31

I found and read an interesting article about Automation Testing done right. Here's the link and my notes.

Links:
* 2013 Website (with slides): [Mehdi Khalili Website Blog](http://www.mehdi-khalili.com/presentations/automated-ui-testing-done-right-at-dddsydney/)
* 2013 Blog Entry: [Maintainable Automated UI Tests](http://code.tutsplus.com/articles/maintainable-automated-ui-tests--net-35089) 
* 2012 Video: [Mehdi Khalili: ‘Automated UI Testing Done Right with Selenium’](http://tv.ssw.com/3444/ddd-sydney-2012-mehdi-khalili-automated-ui-testing-done-right)

I listed to the video talk, but read the blog entry, my notes are from both.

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
  1. dd 
* Apply the Single Responsibility Principle to your code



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