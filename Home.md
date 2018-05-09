Welcome to the CS152ElmProject wiki!
======
Mark Casapao / Week 1

* 4/11/18 1830-2130: Installed Elm (lots of troubleshooting was done) and then created a HelloWorld program with group.
* 4/14/18 1500-1700: Looked up tutorials and examples of simple projects done in Elm.
* Comments: The BitBucket repo isn't working because John Lau's repo has exceeded its share user limit. We're going to remake the repo on GitHub during Monday. 
* Total hours this week: 5 hours
* Total hours on project: 5 hours

Howard Wang / Week 1
* 4/11/18 1830-2130: Installed Elm and created a simple Hello World program
* Total hours this week: 2 hours
* Total hours on project: 2 hours

John Lau / Week 1
* 4/11/18 2030-2130: Installed Elm and created a simple Hello World program
* 4/15/18 2130-2230 : Learning programming language
* Total hours this week: 2 hours
* Total hours on project: 2 hours

Kevin Prakash / Week 1
* 4/11/2018 1830-2130: Got Elm and Brackets (the editor I'm using) working after a great deal of trouble, then worked on figuring out how to create and build a simple program.
* Total hours this week: 3 hours
* Total hours on project: 3 hours

Mark Casapao / Week 2

* 4/20/18 1930-2330: Created the preliminary Elm application with the group via Discord voice, also read some more about the API and read the official guide.
* Comments: The prelim is fully functional, but we need to still implement the answerer's POV, not just the questioner. I will also look into making the HTML actually look nice, because it looks ugly right now.
* Total hours this week: 4 hours
* Total hours on project: 9 hours

Kevin Prakash / Week 2

* 4/20/2018 1930-2330: Created a baseline for the project with the other members, as well as looking more into Elm's API.
* Comments: The baseline for the questioner is working on a very basic level (You can input a question and 4 answers as well as select which answer is correct). The next step will be to save it to a server and retrieve it for people to answer.
* Total hours this week: 4 hours
* Total hours on project: 7 hours

John Lau / Week 2

* 4/20/2018 2130-2330: Created a basic outline for the project with group, looked into more ELM examples.
* 4/22/2018 2130-2330: Read more on ELM. Read on Buttons to see how to go to another html page.
* Comments: The prompt for asking a question and setting questioner's answer is working on a basic level. Need to implement button so that the answer can answer the question.
* Total hours this week: 4 hours
* Total hours on project: 6 hours

Howard Wang / Week 2

* 4/20/2018 2130-2330: Worked with team to create a basic functioning MVC program with textfields and radio buttons.
* 4/21/2018 1900-2000: Learned more about Elm's syntax.
* Comments: The program functions very basically from the questioners POV. The next step is to create the answerer's POV.
* Total hours this week: 3 hours
* Total hours on project: 5 hours

Mark Casapao / Week 3

* 4/28/18 1700-1930: Wrote out comments for readability and also revamped some of the functions. I mostly cleared off redundancies. I also formatted the code so it's slightly easier to read.
* 4/28/18 2000-2200: Worked with the team via Discord and got the program to work in the context of only client-side interactions.
* 4/29/18 1100-1130: Looked up HTML attributes to see how to mess with radio buttons, via input library.
* 4/29/18 2200-2300: Short team meeting to go over the Elm language and prepare for Monday's presentations.
* Comments: The radio buttons are really weird, we're not quite sure how to make it "refresh" the page such that none of the buttons are selected again. We settled with a duct-tape fix where we just had the radio buttons automatically have a choice by default and getting the model to be consistent with it. Also, it looks like May 9 is approaching soon and it's very likely we won't be able to pick up how Elm works with servers/databases. I'll talk to Horstmann about what our options are.
* Total hours this week: 6 hours
* Total hours on project: 15 hours

John Lau / Week 3

* 4/28/2018 2000-2200: Worked with group and made the answerer's point of view, also added voting for the result.
* 4/29/2018 2200-2300: Went over small bugs and what to present on Monday.
* Comments: Bug with radio buttons, it would select the one below
* Total hours this week: 3 hours
* Total hours on project: 9 hours

Howard Wang / Week 3

* 4/28/2018 2000-2200: Worked with team to create the POV for the answerer as well as the results stage showing the number of votes per option and overall correct answer. 
* 4/29/2018 2200-2300: Worked around the radio button bug and prepared for presentation on Monday.
* Comments: The program is functional from a very basic standpoint. It has the features that allow the user to create a question and its options, including the correct answer, and allows answerers to choose which option they think is correct.
* Total hours this week: 3 hours
* Total hours on project: 8 hours

Kevin Prakash / Week 3
* 4/28/18 2000-2200: Worked with the other guys over discord to set up the answering and results PoV
* 4/29/18 2200-2300: Brief meeting to discuss how to fix an issue with the radio buttons as well as our roles for the presentation
* Comments: Radio buttons are being a pain, since they are always set even when they shouldn't be. Have yet to find a suitable fix, but we made a workaround for now. Overall, the project is coming along fairly well and we seem to have utilized the MVC format appropriately, so that's good.
* Total hours this week: 3 hours
* Total hours on project: 10 hours

Mark Casapao / Week 3
* 4/30/18 1500-1630: Looked up how Elm sends HTTP requests to a server, as well as encoding and decoding JSON
* 5/1/18 1145-1230: Spent time digging into comparisons between Firebase and Play Framework.
* 5/1/18 1730-2030: Time spent watching videos on setting up Play Framework, and handling a static model while also handling post/get requests.
* 5/3/18 2200-2300: Play Framework was a lost cause, looked into the Firebase environment as Horstmann suggested. Also began looking into resources for differences from 0.16 to 0.17 to 0.18.
* 5/5/18 2100-2300: Cleaned up the code for Questions.elm and helped decipher the ElmFire syntax through the examples. I also looked into how Signals and Tasks are processed.
* 5/6/18 1700-2300: Tried to help come up with strategies to deal with parsing, using the strange main = Signal HTML structure, and why the database resets upon refreshing the browser. Also began cleaning up the slides and setting up workflow so that the commits are a more even spread. I also looked into more resources to get help, such as the official Elm Slack community.

* Comments: Firebase was a real struggle, especially because none of us have worked with Javascript directly, and also because we have a bare minimum understanding of databases. We had to visit Horstmann almost every office hours, and keep him up to date so that he can give us advice on the next step. A lot of help came from our group asking questions in Slack for the Elm community. There were a lot of experts there that explained very tough concepts.
* Total hours this week: 14 hours
* Total hours on project: 29 hours

Howard Wang / Week 4
* 5/1/18 2200-2300: Meeting to discuss implementation of Firebase within Elm.
* 5/3/18 2200-2300: Researched ways to implement Firebase within Elm v16.
* 5/4/18 2100-0800: Implemented Questioner's point of view.
* 5/5/18 1200-1400, 2000-0400: Attempted to implement Answerer's point of view 
* 5/6/18 1300-1600, 2100-0000: Implemented Answerer's point of view
* Comments: It was pretty hard to incorporate Firebase within Elm based off of limited examples and the fact that our Elm version was downgraded to v0.16 made it even harder. However, we'be managed to get it connected to a database and actually created an application that can send and retrieve information from our firebase account.
* Total hours this week: 26 hours
* Total hours on project: 34 hours

John Lau / Week 4
* 5/1/18 2200-2300: Meeting to discuss implementation of Firebase within Elm, Worked on presentation slides.
* 5/2/18 2200-2300: Worked on presentation slides.
* 5/3/18 2200-2300: Researched ways to implement Firebase within Elm v16, Worked on presenation slides.
* 5/4/18 0100-0200, 2100-2359: Help group in Implementing Questioner's point of view.
* 5/5/18 0000-0400, 2000-2359: help group attempt to implement Answerer's point of view 
* 5/6/18 2359-0200, 2100-0000: help group in implementing Answerer's point of view
* Comments: Slides are in a skeleton structure, need to add our code and style it. ElmFire made it difficult due to it being in 0.16.0
* Total hours this week: 21 hours
* Total hours on project: 30 hours

Kevin Prakash / Week 4
* 1/5/18 2200-2300: Meeting to discuss implementation of Firebase within Elm, experimenting with Firebase.
* 3/5/18 2200-2300: Researched ways to implement Firebase within Elm v16.
* 4/5/18 2000-0000: Worked on implementing Questioner's PoV
* 5/5/18 1700-2300: Further work on implementing Answerer's PoV 
* 6/5/18 1700-2200, 2330-30: Finished functionality for all the elm files
* Comments: All the elm files are finally working, so now we just need to make them look pretty and work on the presentation
* Total hours this week: 18 hours
* Total hours on project: 28 hours