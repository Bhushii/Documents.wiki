POM - Page Object Model
ANT - Another Need Tool
TestNG - Test Framework for test automation
Junit - Unit testing
POI - For data driven testing, supports xls

**IDE** - Firefox Plugin; Prototyping tool; record playback; discover web elements

**Core** - Java script library; all functionality of IDE, RC

**RC** - Remote Control - Also called as Selenium1

**GRID** - Runs test parallel; across multiple platforms

**Web Driver** - works with web browser


-----------------------------------------------------


For web application testing
Heterogeneous 
Content changes in real time
have varying number of access points


Element Locators
1. ID (i) - uniq identifier
2. Name (ii) - uniq identifier
3. CSS (iii) - Theme. CSS is faster than xpath
4. Xpath (iv) - Element position in the webpage; xpath discover on chrome may not be same for other browser. This is due to rendering engine of the browser.
5. UI - 
6. Link - for web links
7. DOM - Document Object Manager - 
8. Partial Link - for long url where some words are matched

if themes not constant to use xpath

http://newtours.demoaut.com/mercurysignon.php
tutorial
tutorial

F12
Inspect Element

//html/body/div/table/tbody/tr/td[2]/table/tbody/tr[4]/td/table/tbody/tr/td[2]/table/tbody/tr[5]/td/form/table/tbody/tr[1]/td[2]/input
xpath=//tbody/tr[1]/td[2]/input

/html/body/div/table/tbody/tr/td[2]/table/tbody/tr[4]/td/table/tbody/tr/td[2]/table/tbody/tr[5]/td/form/table/tbody/tr[2]/td[2]/input
xpath=//tbody/tr[2]/td[2]/input

/html/body/div/table/tbody/tr/td[2]/table/tbody/tr[4]/td/table/tbody/tr/td[2]/table/tbody/tr[5]/td/form/table/tbody/tr[4]/td/input
xpath=//tbody/tr[4]/td/input

name=userName
name=password
name=login

css=[name=userName]
css=[name=password]
css=[name=login]
css=[name=userName][size="20"]