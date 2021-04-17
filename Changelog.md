![](https://www.ashoka.org/sites/default/files/styles/medium_1600x1000/public/old_way_new_way.jpg?itok=3JnbJz4O)
  - [08.02_2021-04-17](#0802_2021-04-17)
  - [08.01_2021-04-15](#0801_2021-04-15)
  - [7.9_2021-04-04](#79_2021-04-04)
  - [7.8_2021-03-14](#78_2021-03-14)
  - [7.7_2021-03-14](#77_2021-03-14)
  - [7.6_2021-03-13](#76_2021-03-13)
  - [7.5_2021-03-07](#75_2021-03-07)
  - [7.4_2021-03-07](#74_2021-03-07)
  - [7.3_2021-03-07](#73_2021-03-07)
  - [7.2_2021-03-04](#72_2021-03-04)
  - [7.1_2021-02-13](#71_2021-02-13)
  - [7.0_2021-01-11](#70_2021-01-11)
  - [6.2_2021-01-04](#62_2021-01-04)
  - [6.1_2021-01-03](#61_2021-01-03)
  - [6.0_2020-12-16](#60_2020-12-16)
  - [5.5_2020-12-13](#55_2020-12-13)
  - [5.4_2020-12-12](#54_2020-12-12)
  - [5.3_2020-11-29](#53_2020-11-29)
  - [5.2_2020-11-28](#52_2020-11-28)
  - [5.1_2020-11-28](#51_2020-11-28)
  - [5.0_2020-11-21](#50_2020-11-21)
  - [4.0_2020-09-25](#40_2020-09-25)
  - [3.1_2020-08-18](#31_2020-08-18)
  - [3.0_2020-08-15](#30_2020-08-15)
  - [2.0_2020-03-24](#20_2020-03-24)
  - [1.0_2020-03-24](#10_2020-03-24)

#### 08.02_2021-04-17
  - On release push snap package as stable

#### 08.01_2021-04-15
  - Added the download option
  - Minor changes

#### 7.9_2021-04-04
  - Fixed a bug in the python code
  - Optimized choco package
  - Added envirorments for GitHub Action on every release

#### 7.8_2021-03-13
  - Fixed a bug

#### 7.7_2021-03-13
  - Added snap package
  - Optimized README.md
  - Optimized wiki

#### 7.6_2021-03-13
  - Optimized launcher (createstructure.c)

#### 7.5_2021-03-07
  - Fixed a bug
  - Added the avariability for not-texual files

#### 7.4_2021-03-07
  - Fixed a minor bug

#### 7.3_2021-03-07
  - Fixed few bugs

#### 7.2_2021-03-04
  - Optimized the change method
  - Added the auto-generate token option
  - Unified the createstructure.c files for
    - Debian/ Ubuntu
    - Windows
  - Optimized README.md
  - Created [wiki](https://github.com/createstructure/createstructure/wiki)
  - Automate Ubuntu package push to launchpad server
  - Optimized choco package
  - Uniformed all to use private templates or the once on createstructure organization
  - create_structure => createstructure

#### 7.1_2021-02-13
  - Change internal team variable (team pointer => team name)
  - Adjust emoji
  - Add a parameter to create a template eg. -temp --template
  - Optimized multithreading on push

#### 7.0_2021-01-11
  - Added Debian package
  - Added Choco package
  - Automate Choco package publishing

#### 6.2_2021-01-04
  - Added emoji :smile: to the output

#### 6.1_2021-01-03
  - Fixed a bug
  - Adjusted variable names
  - Added a method to understand when an answer is positive, this for a more centralized control
  - Added developer/ verbose setting
  - Update .gitignore
  - Added the possibility to add automatically the answers
  - Optimized README.md
  - Now the workflows file are loaded at the end
  - Update workflows

#### 5.5_2020-12-13
  - Add first version of GitHub Actions

#### 5.4_2020-12-12
  - Fixed some bugs
  - Changed the README.md
  - Create a setup method <= easier to use
  - Changed the way to give the tocken, ... => now by CLI 

#### 5.3_2020-11-29
  - removed some untils lines
  - accelerated the code
  - parametrized the folder to be ignored
  - start to use multitreading (41 sec. -> 10 sec.) (I made this test using [this template](https://github.com/createstructure/py-template))
  - optimized imports
  - optimised variables

#### 5.2_2020-11-28
  - Added the website documentation
  - Fixed a bug

#### 5.1_2020-11-28
  - Fixed a bug
  - Add team selection in runtime execution

#### 5.0_2020-11-21
  - Fixed a bug
  - Made a better documentation
  - Optimized the question structure
  - Optimized the questions
  - Added some variables
    - Template sources list
    - Organization name (if you want to save into an Organization)
  - Removed some ununtil variables

#### 4.0_2020-09-25
 ##### Changes
  - Fixed a bug
  - Remove the necessity of insert credentials any time
  - Download in any case, before only if public repo
  - removed unused files

#### 3.1_2020-08-18
 ##### Changes
  - optimized the code
  - added requirements.txt 

#### 3.0_2020-08-15
 ##### Changes
  - add GitHub support with a lot of options (eg. repo private or public)
   
#### 2.0_2020-03-24
 ##### Changes
  - adjusted some bugs
  - improved the program

#### 1.0_2020-03-24
  - Initial version
