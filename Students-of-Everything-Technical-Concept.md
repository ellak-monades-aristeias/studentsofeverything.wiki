#1. Requirements Analysis
##1.1 Evaluation of similar sites
Similar Site: https://diy.org/  
Interesting: Layout, Gamification concept
##1.2 Target Groups
Uploaders: Teachers / Parents / Educational Institutions (Content providers-CPs)
Students: Pupils working on projects
##1.3 Project Types
Maker (constructions)
Storyteller (create a story)
Gamer (games/ serious games)
For each project type the users can gather Badges and change Levels.
##1.4. Projects
Teachers (Content Providers: CPs onwards) can create projects. They have a descriptive title, belong to a certain project type, and have a difficulty level. The teacher defines the appropriate ages, whether or not parental supervision is required and uploads instructions as pdf and images, etc.
##1.5. Gamification
For each accomplished project and depending on the skills required for finishing it, each student gets a badge/some points. When certain points are achieved, the user can reach a new level. The more points a user has, the more difficult it gets to reach the next level. The algorithm for calculating the points will still be defined.

#2. Technical Specification
##2.1 CMS Software
The chosen CMS platform will be Drupal
Drupal is Open Source. The custom code developed for this project will be made available on GitHub. 
TBD: a drupal distribution for easy download and installation of the platform.
Languages -> Greek (for the time being)
##2.2 Hosting
In terms of competence and response speed fusioned.net can be recommended.
The following offer would be suitable: “Standard Enterprise Hosting”, see https://www.fusioned.net/enterprise-hosting.php . since 3 domains can be used. The offer includes a “Free Comodo Positive SSL certificate”. We must investigate if a higher level certificate may be necessary. CloudFlare (website accelerator, Content Delivery Network) is also included in the offer. Backups can take place every 4 hours (R1Soft)

##2.3 Operational Management / Installation
Drupal7 core will be installed with all necessary module and theme files.
The setup of the email server for handling mails will be included.
Mails needed will be defined.
After the installation security updates must take place in regular intervals or if a security update is available as soon as possible.
The code must be made available on GitHub 
##2.4 Configuration / Programming
###2.4.1 Users
We have two kinds of users: Content Providers and Students
Users have the following fields:
* Full Name (only CPs)
* Username
* Password & password confirmation
* (Parent) Email
* (Parent Approval)
* Year of Birth (only Students) 
* Avatar (Students pick from 3 predefined, CPs photo upload)
* Role (Parent, A’, B’, C’ education degree teacher, Institution)
* Score (Students)
* Level (Students)

###2.4.2 Content Types / Fields
We will have the following Content Types
* Project
Project is the Content Type that contains all information related to a Project submitted by a CP and has the following fields:
    * Title
    * Short Description
    * Materials needed
    * Instructions
    * Suitable for ages
    * Parental presence necessary
    * Photos
    * Video links
    * Uploaded files
    * (download instructions as pdf only for subscribed)
    * Points to be earned?
    * Taxonomy: Difficulty
    * Taxonomy: Badge (Maker, Storyteller, Gamer)
    * State (Draft, Pending, Online)
    * Like Flag (1-to-N)
    * ToDo Flag (1-to-N)
    * Rated (1-5 stars)

* My Project
My Project is a Content Type which creates a relation between one Project and one Student, contains details on the work the student has done on the project and has the following fields
    * Student Photo from his/her own implementation
    * Original Project (reference to Project)
    * What I Learned (Text field)
    * What I Liked (Text field)
    * Difficulties (Text field)
    * Suggestions to other Students (Text field)
    * Rated (1-5 stars) 
More may be defined at a later stage

###2.4.3. Taxonomy
Taxonomy is a drupal-way of dealing with several categories and is very useful in sorting, filtering, searching
The following Taxonomies will be used:
* Badge (Maker, Storyteller, Gamer)
* Difficulty Level

###2.4.4 Pages (aim, layout, content, wireframes)
See also File <<Website Concept_Botanic&Organic.pdf >> by Nodira S.
* Start Page
    * Big Image on top
    * About (1-2 lines)
    * Login
    * Some Projects
    * On the footer of the homepage: links to information on the company

* Project page
Contains list of available Projects. Users can set filters to speed up search process and sort projects.
* Project detail page
    * Project title, description etc
    * Photos, video links, pdf files
    * Like, add to your todo list, download instructions
    * You may also like: selection of other projects
* User Profile
All contain a widget with the avatar and some extra info (wall of fame, etc)
For CPs: Online projects, Pending Projects, Draft Projects
For Students: ToDo-Doing Projects, Finished Projects
* Page not found
Message Page not found + proposals for projects
* Project moderation queue
Admins see at a glance all projects that are in the “pending” state and can put them “online” or send them back to the author (add a comment visible only by the author would be the quickest solution) then they get the state “draft” again
* Avatar moderation queue
Admins see at a glance all new avatars and can replace those that are not suitable (eg face shown) and send them back to the user
* Other pages : About, Contact us, FAQs, etc

###2.4.5 Search / search results
Search Filters: badge, difficulty
Sort order: Most popular, best rated

###2.4.6 Blocks / Views
Connection with social networks

###2.4.7 SEO / Google Analytics
Installation of relevant modules. Keywords must be provided for metatags


