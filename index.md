---
title: VJ Bhetwal | Computer Science ePortfolio
---

<style>
@import url('https://fonts.googleapis.com/css2?family=VT323&display=swap');

/* Retro terminal typography; keep the existing GitHub Pages layout and colors. */
body {
  font-family: 'VT323', 'Courier New', monospace;
  font-size: 21px;
  line-height: 1.45;
}
h1, h2, h3, h4, h5, h6,
.project-name, .project-tagline, .site-title {
  font-family: 'VT323', 'Courier New', monospace;
  line-height: 1.2;
  overflow-wrap: anywhere;
}
h1, .project-name, .site-title { font-size: clamp(34px, 5vw, 48px); }
h2 { font-size: clamp(28px, 4vw, 36px); }
h3 { font-size: 27px; }
h4, h5, h6, .project-tagline { font-size: 23px; }
code, pre { font-family: 'Courier New', monospace; }

/* High-contrast monochrome palette. Preserve the original Jekyll layout. */
html, body {
  background: #000 !important;
  color: #fff !important;
  color-scheme: dark;
}
header, main, section, footer, .wrapper, .page-header, .site-header,
.main-content, .site-footer, #header, #main-content, #main_content {
  background: #000 !important;
  color: #fff !important;
  border-color: #555 !important;
}
h1, h2, h3, h4, h5, h6, .project-name, .project-tagline, .site-title,
p, li, blockquote, strong, em, .main-content {
  color: #fff !important;
}
a, a:visited {
  color: #fff !important;
  text-decoration: underline;
  text-underline-offset: 3px;
}
a:hover { color: #ccc !important; }
hr, h1, h2, h3, table, td, th, blockquote { border-color: #555 !important; }
pre, code, .highlight { background: #151515 !important; color: #fff !important; }
</style>


# VJ Bhetwal — Computer Science ePortfolio

Southern New Hampshire University · CS 499 Capstone

[Professional Self-Assessment](#professional-self-assessment) · [Code Review](#code-review) · [Original Artifact](#original-artifact) · [Software Design and Engineering](#software-design-and-engineering) · [Algorithms and Data Structures](#algorithms-and-data-structures) · [Databases](#databases)

## Professional Self-Assessment

[Download self-assessment (Word)](CS499_07_Professional_Self_Assesment.docx)

When I began college in 2019 I did not know what I wanted to do with my life. It wasn't until I discovered programming that I knew I wanted to make it a career. Before coming to SNHU I was studying Computer Science at Virginia Tech. Sadly because of some personal issues I dropped out and for a while didn't know what I wanted to do. With the help of my family I was able to get back on track. For the last four years I have been working in retail and there have been times when I doubted myself and what I could do in life. Something that doing my degree has helped me with is realizing that I am more capable than I thought. I am more confident in my skills now, particularly from doing the Smart Thermostat project in this capstone course. While there is still a lot that I need to learn I am sure about my choice to become a software engineer.

Something that I have missed from going to a regular university while going to SNHU is being able to work with other students. We did have discussion boards in our classes but I don't think that it completely replaced the interaction of working with other people. It did give me a chance to see how other students solved the same issues that I was solving. In my Software Development Lifecycle class (CS 250) I learned about how a software development team works and how tools like Agile can be used to manage the development of an application. While I have mostly programmed on my own I do have some experience in a team setting from my retail job. I want to improve my skill of working with others in a software development setting.

While I wish I could get out of retail, I believe that I have learned a lot of my soft skills from my experience in retail. Without even knowing it, a lot of the skills that I picked up in the past four years have transferred to other areas of my life such as school. One thing that I have learned from dealing with management, coworkers and customers is the ability to communicate with people of various backgrounds and the ability to adapt communication based on whom I am communicating with. This skill is very important in computer science since not all people who work on the development of an application will have the same level of technical knowledge. During my time at SNHU I have been required to document technically, present and explain my rationale for decisions made while developing applications. One instance of this was the code review that I did for this capstone course in which I had to describe what my current application did and why I wanted to enhance it.

A large part of my introduction to data structures and algorithms was through my experience at Virginia Tech. Upon returning to college I discovered that a great deal of what I learned from my first try at getting my degree was still there. SNHU allowed me to expand on that knowledge and use it in applications that were of interest to me. For example, in my Smart Thermostat application I used a deque to hold the last 10 temperature readings and a rolling-average algorithm to find the average of those readings. One reason that I used a deque was so that I could keep adding readings without keeping all of the readings that the application had taken. I think that it is equally important to understand why a certain data structure or algorithm should be used for a problem as it is to know how to use it.

In my view there is a distinction between programming and understanding computer science. A thing that I have enjoyed about my time at SNHU is understanding the relationship between various parts of an application. Before coming to SNHU I did not have much exposure to databases. The application which gave me a good insight into this area was the Travlr Getaways application which I built in Full Stack Development (CS 465). This allowed me to create a full stack web application using MongoDB, Express, Angular and Node.js. The part of the project which I found fascinating was the ability to pull data from a database, manipulate it on the back end and display it to a user on the front end. Understanding the interaction of these technologies and the software development lifecycle has given me more confidence in my skills as a developer.

Something else in software development that I have come to appreciate more is security. I believe that security should be considered during the development of an application and not after the application is done. From my classes Secure Coding (CS 405) and Reverse Software Engineering (CS 410) I learned how to examine code, find weaknesses and possible solutions to mitigate those weaknesses. I also learned that simply because an application functions correctly does not imply that it is secure. One way that I was able to put some of what I learned into practice in my capstone project was using parameterized SQL queries to store and retrieve data from my SQLite database. Going forward I want to improve my skills in finding vulnerabilities in the development phase of an application.

For my ePortfolio I decided to take the Smart Thermostat application which I did for my Embedded Systems class (CS 350) and extend it. The reason I picked this application was because it gave me the opportunity to use a lot of the things I have learned so far in one application. The first thing I added to the application was a Flask based web dashboard to show the data from my thermostat. The second thing I added was a deque and a rolling average algorithm for the temperatures. Finally, I added an SQLite database to save the temperature and humidity data per minute and changed the dashboard to show the last 20 readings. In doing all of these additions I ran into a lot of problems with both hardware and software and debugging. This also showed me the need to test parts of an application separately before connecting it to the rest of the application. All of these additions show my understanding of software design and engineering, algorithms and data structures and databases.

The thing that I am most proud of about my Smart Thermostat application is that it is something that I made and can still work on after I graduate from college. I am still thinking of ways I can use what I have made to make something else like a climate controlled terrarium. I believe one of the biggest things that I have learned from my education is that making something is not as scary as I thought it would be. It is quite satisfying to have an idea and then work towards figuring out how to make it happen and finally see it happen. Thinking about where I was a few years ago and where I am now I am proud of myself for continuing my education. I know that I will not stop learning when I graduate but I feel that I have the base to keep learning and become a software engineer who can create things that he is interested in.

---

## Code Review

[Watch my Smart Thermostat code review on YouTube](https://youtu.be/E_ArkNLLYVA)

The code review presents the original CS 350 application and the planned enhancements for CS 499.

---

## Original Artifact

Smart Thermostat — CS 350 Emerging Systems Architectures and Technologies. The original Python application uses a Raspberry Pi, an AHT20 sensor, an LCD display, LEDs, physical buttons, and a state machine to implement thermostat functionality.

[View original source code](https://github.com/vjbhet/vjbhet.github.io/tree/main/CS499_00_Original_Artifact)

[Hardware and development setup](hardware-setup.md)

---

## Software Design and Engineering

[Download original milestone ZIP](CS499_01_Software_Design_and_Engineering_Original_Submission.zip) · [Download narrative (Word)](CS499_04_Software_Engineering_Narrative.docx)

### 1. Artifact Description

The artifact I selected is a smart thermostat that I created and presented in the class CS 350 Emerging Systems Architectures and Technologies in early 2026. To create this project, I utilized a Raspberry Pi and Python along with a variety of other hardware including an AHT20 temperature and humidity sensor, a 16 x 2 LCD screen, LEDs, and physical buttons. My original program uses a state machine to cycle between off, heat, and cool modes. In addition to cycling between those three states, my original program allows me to enter a desired (target) temperature and displays some information on the LCD display. My original program also sends a message of its status via a serial connection.

To enhance my CS 499 version of this project, I maintained all of the original functionality of the thermostat while expanding it into an environmental monitoring system that may also be accessed through a web browser. The image below is a photo of the physical circuit and display I used for this project.

![Photograph of the physical Raspberry Pi thermostat circuit and LCD display](01-figure-1.jpeg)

### 2. Reason for Selection and Improvements

I selected this artifact as one of the artifacts I have worked on that allowed me to work with both software and physical hardware. I wanted to take advantage of something I had already completed and demonstrate my ability to add to it’s design without losing it's original function. The largest limitation of my CS 350 version of the thermostat was that most of the time I would have to physically look at the LCD to view any information related to the project. Using Flask I enhanced this project by creating a web interface allowing users to access the current temperature, humidity, operating mode, and target temperature of the thermostat from a remote location on their own network.

In addition to the web interface I created a JSON API endpoint. I also created an HTML, CSS, and JavaScript dashboard that auto-refreshes its reading. The thermostat maintains a "shared" status dictionary that stores its values during execution. The web interface will periodically poll the shared status dictionary for updated information rather than accessing or modifying the hardware directly. The black-and-white dashboard pictured below is the completed interface. I feel that this modification demonstrates my ability to integrate disparate software components and make an existing application more user-friendly and usable.

![Completed black-and-white Flask web dashboard](01-figure-2.png)

### 3. Course Outcomes and Enhancement Plans

This enhancement demonstrates progress towards course outcomes #4 as this outcome emphasizes utilizing computing tools and techniques to develop applications that provide value. Utilizing Python and Flask, I extended an existing embedded application into a system that utilizes a browser based interface. I also demonstrated good software design practice by segregating the operation of the physical thermostat hardware from the requests generated by the web interface. Instead of substituting the original state machine for control purposes, I retained the physical controls and utilized the information they manage to support the dashboard.

While my overall outcome-coverage plans remain unchanged, this milestone focused on software design and engineering. While there are several areas that I am planning to focus upon for the remaining enhancements, including rolling averages, deques for recent sensor readings, and threshold-based alerts to address algorithms and data structures, I am currently planning to store temperature and humidity readings every minute for a minimum duration of two weeks so I can demonstrate database functionality and historical analysis capabilities. These features are not included within the scope of this milestone.

### 4. Reflection on the Enhancement Process

Through completion of this development/enhancement process, I have come away with a better understanding of how a web application interfaces with another Python program. Initially, I began development by developing a simple Flask route, then provided sample JSON data before connecting the API to real-time sensor readings and building a dashboard that refreshed via JavaScript. By completing individual components prior to integration helped increase my understanding of each component's role and responsibilities. Additionally, I gained knowledge regarding the utilization of threads and potential issues associated with handling common variables in multiple contexts simultaneously due to simultaneous operation of the thermostat hardware and web server.

As mentioned previously, the majority of difficulties experienced were not solely related to development of the dashboard but were instead obtaining functional connectivity between my Raspberry Pi environment (which had been non-functional since graduation) and establishing a functioning configuration for my Python virtual environment. Prior to establishing functional connectivity to my serial port/GPIO hardware, I needed to establish SSH connectivity, resolve permission issues relating to serial port/GPIO hardware usage, resolve syntax errors as encountered throughout development. Through review of error messages and incremental changes in code base, I was able to successfully obtain operation between original thermostat hardware and web-enabled dashboard. This process further reinforced to me that enhancing software includes more than just providing additional functionality - it includes troubleshooting, testing, and understanding interactions between various components of a system.

---

## Algorithms and Data Structures

[Download original milestone ZIP](CS499_02_Algorithms_and_Data_Structures_Original_Submission.zip) · [Download narrative (Word)](CS499_05_Algorithms_Narrative.docx)

### Artifact Description

I continued to work on developing my Smart Thermostat application, which I had completed in Embedded Systems (CS 350). My prior enhancements involved creating a Flask-based dashboard with a web interface to control the thermostat. In order to further enhance my application, I focused on creating additional functionality through algorithms and data structures. Specifically, I worked on implementing a method to collect recent temperature readings and calculate their average via a deque and rolling-average algorithm.

### Reason for Selection and Improvements

I selected to continue to develop the features of my Smart Thermostat application since it is one of the few applications I've developed where I've been able to apply many of the concepts I've learned in my studies at a university. The primary reason I selected this enhancement was to create a deque data structure to store the last 10 temperature readings provided by the sensor. Additionally, I created a rolling-average algorithm that calculated the average temperature from those same readings. This application limits the number of temperature readings stored to maintain continuous processing of new data without unnecessary storage of old data. I feel that these enhancements show my knowledge of how applying algorithms and data structures may be used to enhance an existing application and keep it functional.

### Course Outcomes and Enhancement Plans

I think I progressed towards attaining Course Outcome Number Three, which is based upon design and evaluation of computing solutions using algebraic principles and proper use of computer science methodologies. The two types of data structures I created (deque) are examples of how you may apply algorithms and data structures to process temperature readings received from your Raspberry Pi. While I was unable to complete all of the enhancements I initially proposed, I am certain that the enhancements I did make are examples of progress toward Course Outcome #3. If there is enough time, I would like to add the rest of the functions in my ePortfolio at completion.

### Reflection on the Enhancement Process

Through the development of the enhancements for my Smart Thermostat application, I obtained a greater comprehension of how algorithms and data structures could be integrated into a previously developed project. The largest obstacles I had were when running the code on my Raspberry Pi. First, I experienced a GPIO permission error that prevented me from reading hardware. When researching this issue, I determined that I could correct the issue by altering permissions for GPIO through the terminal. Once I overcame this obstacle, I experienced another issue resulting from a misspelling of a variable name. The misspelling was corrected once I reviewed the error message. Once I resolved both problems, I successfully compiled and ran my code, verifying that the rolling-average algorithm functioned properly. A significant problem that I face is poor time management. I consistently fall behind on assignments and finish them near deadlines. Even though I did not complete each enhancement that I had envisioned, I was able to implement and test the core functionalities. Overall, this experience emphasized the necessity of troubleshooting, focus on detail, and improved time management as I move forward with being a software engineer.

---

## Databases

[Download original milestone ZIP](CS499_03_Databases_Original_Submission.zip) · [Download narrative (Word)](CS499_06_Databases_Narrative.docx)

### Artifact Description

I have been developing my Smart Thermostat application that I built for my Embedded Systems class (CS 350). The last two improvements were adding a web dashboard and using the rolling average method to get the average of the last 10 readings. As my third improvement I would like to make my application capable of storing data. This was done by adding an SQLite database that will store temperature and humidity data per minute. Also, I updated the web dashboard so that one could see the last 20 readings from the database.

### Reason for Selection and Improvements

A reason why I decided to further develop my Smart Thermostat application is due to the fact that it allows me to apply most of what I have learned while at SNHU in one application. Before this improvement I was able to access the current humidity and temperature of my room but there was no way to look back at past readings. With the implementation of a database I was able to add the capability to my application to save the data even when the application is not active. To create and store/retrieve data from SQL queries I wrote a new python file. I also modified my Flask application so that the web dashboard could pull data from the database. In my opinion this is a nice feature for my ePortfolio since it shows knowledge about utilizing databases for extra features to applications.

Figure 1. Functions used to create the database, store information, and retrieve information.

![Functions for creating, saving to, and retrieving data from the SQLite database](03-figure-1.png)

Figure 2. Temperature and humidity readings retrieved from the database.

![Stored temperature and humidity readings](03-figure-2.png)

Figure 3. Updated web dashboard displaying current and historical sensor readings.

![Updated dashboard with live and historical readings](03-figure-3.png)

### Course Outcomes and Enhancement Plans

I feel that I have satisfied my own goals for Course Outcome Number Four which is to apply proper tools, skills and techniques to create useful computing solutions. In contrast to my last enhancement I was successful in achieving most of the features that I intended to have. I was also partially successful at Course Outcome Number Five by limiting access to data in the database and utilizing parameterized sql statements to prevent SQL Injection attacks. For future improvements I don't see any big changes to what I initially intended. My main goal will be to finish up my ePortfolio and fix any outstanding problems from the last few weeks.

### Reflection on the Enhancement Process

While I have used databases before in other classes I felt that this enhancement gave me a good insight into how they can be used. A feature that I found very cool was the ability to read data from a sensor, save it to a database and then pull it out and show it on a webpage. The first problem that I ran into was the same one that I had with my Raspberry Pi in my last enhancement where I didn't have enough permissions. I fixed this problem by altering the permissions via the command line. Another problem that I ran into was that my LCD and Web Dashboard were not showing temperature/humidity values once I added the database support. Upon looking at my code I discovered that the problem was due to bad indentation. With the correct indentation I was able to get everything back up and running. A difference in how I did this enhancement was that I tested and implemented each function separately. I felt that this made the whole process much simpler to follow and debug if there were any problems. This is something that I would like to carry on with for future projects.

---

[Return to professional self-assessment](#professional-self-assessment)
