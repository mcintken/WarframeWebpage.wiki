# Warframe Information Webpage
### Quick summary 
This started off as a personal project to learn the basics of web development. Had very little prior experience with web development besides capstone project, and messing around with Chrome's developers tools. Warframe doesn't have a site that shows game information outside of the game itself. Decided I wanted to make one utilizing their API to look things up without having to be signed into the game. This resulted in the creation of this local web-page that work on when I have some time.

### Research / Planning
Since I didn't know pretty much anything about how to make a web-page other then the really simple ones, I decided to learn how. I started of by reading through _Beginning HTML, XHTML, CSS and JavaScript_ and _Learning Web Design_. Both of these books where helpful in learning new things about designing a website and how to build it. They taught important concepts and proper syntax for writing the files. The other book _Web Development with JQuery_ was useful for short-handing some of the JavaScript to write it simpler and in a more readable way. W3Schools.com was a useful site because it helped with trying to figure out how to make a navigation bar, progress bar and more. It provides useful lookup of commands/syntax for HTML, CSS, JavaScript and provides examples on how to use them.

After the initial reading and learning about how to create the website it was time to start thinking about how I wanted it to look and what information I had access to. This required using an API that the game provides. The API information and calls were from the site: https://docs.warframestat.us/#. From there is it was time to start coding and creating the local webpage.

### Requirements
This section includes a list of capabilities that should be included in the Local Website
1.	Almost real time updates (dependent on API)
2.	Internet connection required
3.	API working (not down)
4.	API remains in current layout/form (subject to change at anytime)

### Constraints
The constraints below outline some of the restrictions placed on the completion of this local webpage
1.	Lack of access to some information (Kuva missions, Ayatan treasure, Clem, etc)
2.	Formatting of JSON elements in a specific way (example: 2018-05-26T03:03:05.000Z), layout is also not consistent across the board

### Guidelines
The following guidelines are suggestions that should be followed as best as possible in order to get this program to work.
1.	The code should be written in HTML, CSS, JavaScript. jQuery and AJAX can be used to help with clean/simple code
2.	PS4 page is the most important page to get working and should have the main focus
3.	Use libraries as much as possible to simplify the code that you have to write


### Assumptions
Some assumptions were made regarding the program and are as follows
1.	JSON API calls have a valid JSON that is formatted correctly
2.	The API call will return a JSON

### Software Design
**Overall Design**   
As this is the first time I had built my own local website from scratch there was a steep learning curve in the beginning. I wasn’t sure how to go about it at all. The readings helped give standards on how everything should look with examples so that gave me an understanding of how to make a basic layout. Also it took a while to plan out how I wanted it to look. It helped to look at other sites and take some inspuration from how they went about doing things

I decided that I wanted to separate the different version of the site for PS4, XB1, and PC because they would all have different versions of the same types of information. It would simpler to keep these separate and have different HTML and JS files for these because they would all have different API calls that could return JSON's that were all different. Depending on how complicated the design was I would have different CSS but I decided to keep it in just one CSS file that kept the design the same over all of the pages. 

**Software Engineering**   
After the initial planning of how I wanted it to look and the readings it was time to start coding it out. I focused on first creating the navigation bar and having it link to different HTML pages for PS4, XB1 and PC. After that I thought about having a “fake” contact page so I added that as well. At first I had it as a bright page and I was working on it mostly in the evening or at night so it was very bright. This helped influence the design aspect of making it in “night mode”, were the page would be dark to help looking at it during the night. 

From there I focused on the PS4 page and trying to read in the information from the API. The API formatting wasn’t consistent with how it would be laid out so this slowed down on trying to get to the information I needed from the API. Another task was trying to figure out how to call into the API and get the JSON in the first place. I didn’t know how to do that so I found that I could do an AJAX call to get the JSON from the API. This would save the JSON as a variable that I could use to read from and load the information I needed. I spent a couple of hours each night working on the project that added up to about 20-25+ hours a week on the project to get it working.

### Testing
I tested it pretty thoroughly as I went and only focused on adding one thing at a time. Since it was a local webpage and HTML it was pretty easy to see if it worked or not because it would either show up or not on the screen. The google Chrome Developer tool was also useful for debugging with the console and its error notifications. I would first get it to parse the information and console log it to make sure it worked and was correct. I would compare it to the information in the game and made sure it would match. 

Furthermore the JSON wasn’t easily readable if you just looked at it in a url so I had to copy it and paste it into a formatter so I could easily read in the file. It was a lot of small changes/updates and then test to make sure it was working correctly in the beginning and trying to figure out problems as I went. One problem is that the information is time based so I had to solve the problem of what to do when the timers expired or if new items were added to the JSON and to add them to the site.	 I also tested it on different browsers to make sure it worked on them as well.

### Accomplishments and Lessons Learned
This project started off by learning a lot about HTML, CSS and JavaScript. After learning the basics of how this works then it was time to figure out how I wanted it to be laid out. The capstone, CSS 360 and CSS370 helped with this because it made me think about how will it be used and to lay out the information that will give me the information I want near the top so I don’t have to scroll. To think about the user and how they will be using the product. Also had to think about additional items and how well it will scale if I keep adding more items.

This was the first time that I had ever done something on this scale outside of school. It was a challenging experience going through the whole process from designing to coding the program. On the other hand it was a great learning experience.

### Future Work
Future work for this could be improving the user interface and design of it. The design is a bit rough as it was my first attempt designing this site and trying to get it laid out the way I wanted it to be. I am happy with this layout but if I had more time I would of looked into figuring out how to do a button to change the mode of the site to something like a command line version or a retro version. 

Some additional features would be to add events section, persistent enemies, kuva missions and more. Sadly, some of this information isn’t giving in the API so I can’t get access to this information. The other ones can be added but currently there is no events or enemies so I can’t build these sections as I don’t know what the JSON looks like. Currently it is [] which doesn’t tell you anything. Adding some validation for to make sure the JSONS are empty would be a good idea as well. 

Also looking into more of the general information that the API provided like Arcane, Frames, and weapon information/statistics to see if I can provide a clean way to look at and access this information.

### References 
Duckett, Jon. _Beginning HTML, XHTML, CSS, and JavaScript_. Wiley, 2010.      
“HTML.” _W3Schools Online Web Tutorials_, www.w3schools.com.            
Robbins, Jennifer Niederst. _Learning Web Design_. 3rd ed., O'Reilly Media, 2007.            
York, Richard. _Web Development with JQuery_. Vol. 1, Wiley, 2015.           

### Appendix/Image of site
![PS4Image_0](https://github.com/mcintken/WarframeWebpage/blob/master/GIT_Images/PS4_0.jpg)
![PS4Image_1](https://github.com/mcintken/WarframeWebpage/blob/master/GIT_Images/PS4_1.jpg)
![PS4Image_2](https://github.com/mcintken/WarframeWebpage/blob/master/GIT_Images/PS4_2.jpg)
![PS4Image_3](https://github.com/mcintken/WarframeWebpage/blob/master/GIT_Images/PS4_3.jpg)

### Top of PC/Xbox1 pages
![PCImage_0](https://github.com/mcintken/WarframeWebpage/blob/master/GIT_Images/PC_0.jpg)
![XB1Image_0](https://github.com/mcintken/WarframeWebpage/blob/master/GIT_Images/XB1_0.jpg)

### Arcanes & Weapons page
![ArcImage_0](https://github.com/mcintken/WarframeWebpage/blob/master/GIT_Images/Arc_0.jpg)
![ArcImage_1](https://github.com/mcintken/WarframeWebpage/blob/master/GIT_Images/Arc_1.jpg)
**Zoomed out overview of Arcanes**   
![ArcImage_2](https://github.com/mcintken/WarframeWebpage/blob/master/GIT_Images/Arc_2.jpg)   

**Weapons**
![WeapImage_0](https://github.com/mcintken/WarframeWebpage/blob/master/GIT_Images/Weap_0.jpg)
![WeapImage_1](https://github.com/mcintken/WarframeWebpage/blob/master/GIT_Images/Weap_1.jpg)
![WeapImage_2](https://github.com/mcintken/WarframeWebpage/blob/master/GIT_Images/Weap_2.jpg)
**Zoomed out overview of weapons**    
![WeapImage_3](https://github.com/mcintken/WarframeWebpage/blob/master/GIT_Images/Weap_3.jpg)