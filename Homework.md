This doc is updated daily, with the newest assignment at the top. Different goals for the night are listed in order of importance (i.e. do #1 first, then #2, etc).

## Friday, June 30

Next week, you'll work on a larger-scale Rails project to practice the skills you've learned in Rails, including:
- views
- associations
- authentication

Spend some time this weekend reviewing Rails and/or Ruby.  Here are some ideas:
1. Find a Rails guide you haven't read, and dive in!
2. Review labs from this week, focusing on an area where you feel less comfortable (associations? querying the database through Active Record? view helpers?).


## Thursday, June 29
1. Do your best on the [asset pipeline exercises](https://github.com/SF-WDI-LABS/rails-asset-pipeline/blob/master/exercises.md) (ignoring the bonus challenge).
1. To get a jump start on tomorrow, [watch about 10-minutes of this video](https://www.youtube.com/watch?v=WBJ3hdcM7G8&feature=youtu.be&t=5m16s) in which rubyist Jim Weirich live-codes a "number to roman numeral" converter, using the [Test Driven Development methodology](https://en.wikipedia.org/wiki/Test-driven_development) of "red", "green", "refactor". Don't worry about the exact code he is writing -- we'll be using a different setup in class. But try to understand his _approach_ and his _process_. What stands out? What is surprising?

## Wednesday, June 28

1. In preparation for tomorrow, read the [asset pipeline rails guide](http://guides.rubyonrails.org/asset_pipeline.html), sections 1 and 2. As you read, jot down answers to the following questions in your own words:
- What is fingerprinting, and how does it relate to caching?   
- Why does the order of the files listed in the manifest matter?  
- How should I use built-in view methods to include image assets in my HTML?   
- How should I use built-in view methods to include image assets in my CSS?  
- I want to use an external library that doesn't have a gem. Where should I put the library's code (what directory)?



2. Add authentication to your pet lab.  Don't create a `User` model! Instead, add authentication for the `Owner` model. Use the <a href="https://github.com/SF-WDI-LABS/rails-auth/blob/master/tutorial.md">auth lesson tutorial</a> (caution: use `before_action` instead of `before_filter`) or the instructions from <a href="https://github.com/SF-WDI-LABS/public-library-app/blob/master/1_users_and_auth.md">library app part 1</a> as a reference. 

## Tuesday, June 27
1. Review cookies & sessions.
2. Dive in to <a href="https://github.com/SF-WDI-LABS/rails-pet-lab#part-v-owner--pet-validations">Pet Lab Part 5</a>. This step combines error handling and user sessions to create "flash messages". Aim to finish the section that deals with owners, then feel free to move on to the pet portion if you have time. (If you'd like to review part 1, you can check the <a href="https://github.com/SF-WDI-LABS/rails-pet-lab/tree/part-1-solution">part-1-solution branch</a>.)

## Monday, June 26 
1. Get as far as you can with the Rails [pet lab](https://github.com/SF-WDI-LABS/rails-pet-lab). You should definitely aim to finish part 1, setting up the pet-owner association. 
  * Right after cloning, run `bundle update` and `bundle install` to update and install gems. 
  * Run `rails routes` and pay special attention to the way routes are set up for pets and owners!  

## Friday, June 23 (Weekend Homework)
1. This weekend we'll be doing a "time trial" style build of a [bog app](https://github.com/SF-WDI-LABS/rails_bog_app). How fast can you build an app in rails? Can you beat your own time? Take notes as you go along. Build that muscle memory!

## Thursday, June 22
1. Continue with [Rock'n Rails](https://github.com/SF-WDI-LABS/rock-n-rails).
1. Read up on [Layouts and Rendering in Rails](http://guides.rubyonrails.org/layouts_and_rendering.html) and any other rails guides that pique your interest.

## Wednesday, June 21

Tomorrow we begin using Ruby on Rails, a Ruby framework that is an alternative to Node and Express for developing web applications!  Tonight, explore a few of the resources that are available to you:

1. The Rails project has an excellent series of [**Guides**](http://guides.rubyonrails.org/)! Guides are great resources especially when you have a broad goal or topic area (partials? Active Record associations?) but don't know exactly which method names to search for. 

    For tonight, **read and follow along with chapters 1-4 of the [Rails getting started guide](http://guides.rubyonrails.org/getting_started.html)**. This should take about **an hour** including the steps below. Pay special attention to the following questions:
      * What are the guiding principles of Ruby on Rails?
      * What does the terminal command `rails new blog` do?
      * Spend 10-15 minutes exploring the directories and files Rails creates for you! For example, what do you think `app/views/layouts/application.html.erb` is doing for the project? How about `Gemfile`?
  <br>

2. You'll also spend a lot of time with the [Rails **API** documentation](http://api.rubyonrails.org/).  This is a great resource when you need some specific information about a particular Rails method.  **Read the "Welcome to Rails" section of the API documentation home page**. This should take around **15 minutes.** Prepare to share your answer for the following question:
      * Which technologies you've used seem closest to Rails's Models, Views, and Controllers?




## Tuesday, June 20
Take more time with either of our labs from today (Monsters or Go Fish), working through the questions you still had & continuing towards stretch goals.

Also, make sure you TURN IN your Ruby method drills with a pull request by tomorrow morning.

## Monday, June 19
1. Do [this reading](https://github.com/SF-WDI-LABS/ruby-oop-reading) on object-oriented ruby. It will review many of the things we talked about today, and also give a PREVIEW of Inheritance, which we will talk about tomorrow.
1. Take a stab at the [wheel of fortune](https://github.com/SF-WDI-LABS/wheel_of_fortune) lab. Try to get all the tests passing. If you have time, modify/extend the game as you see fit.
1. Continue plugging away at the method drills.

## Friday, June 16 (weekend!)
1. Continue working on the [Ruby method drills](https://github.com/SF-WDI-LABS/ruby-method-drills). I recommend you work in this order:
  * `arguments.rb`
  * `strings.rb`
  * `numbers.rb`
  * `hashes.rb`
  * `iterators.rb`

I expect you to DEFINITELY get through `arguments` and `strings`, and also to start working on `numbers`. We will talk about questions you have from those 3 on Monday morning. You will need to TURN IN your solutions to ALL of the method drills by Wednesday morning, so the further you get through these this weekend, the less you'll need to do Monday or Tuesday nights, when you'll also have other code to work on. (Stretch challenges, as usual, are optional.)

## Thursday, June 15
1. Prepare your lightning talk! We will present first thing in the morning.

## Tuesday, June 13
1. Get as far into this [MERN-CRUD](https://github.com/SF-WDI-LABS/MERN-CRUD-Lab) tutorial as you can (Sprint 5 deals with AJAX, and Sprint 6 deals with Update/Delete). Unfortunately it will involve a lot of copy/paste, but it will give you a sense of how a full CRUD React app could be structured.
1. Tomorrow we will be doing a react "build day", so brainstorm a few ideas -- it could be an API mashup, a game, or a CRUD app. Whatever you want to practice. You will have all day to build it. You are welcome to work in pairs.

## Monday, June 12
1. To practice your React/Ajax skills, we'd like use to create a simple [Reddit Viewer app](https://github.com/sf-wdi-38/react-reddit-viewer). Give it your best shot. We'll review in the morning.

## Friday, June 9
1. Continue working on the [React Todo app](https://github.com/SF-WDI-LABS/react-todo-walkthrough-jquery) that we started in class on Friday afternoon. Please ensure that you get through at least sprint 3, using AJAX. We will go over those sprints on Monday morning, and also do sprints 4-6.
2. Take some time to read the [React Component documentation](https://facebook.github.io/react/docs/react-component.html). It's quite thorough, and helps to explain how the different lifecycle hooks relate.

## Thursday, June 8
Continue practicing React basics & JS class syntax. Read [this blog post](https://hackernoon.com/how-it-feels-to-learn-javascript-in-2016-d3a717dd577f) for a laugh.

## Monday, June 5
P1! Friendly reminder to deploy as often as possible, so that you can more clearly isolate at which set of changes you broke Heroku!

## Thursday, June 1
P1! If you're approved to code, then code or review Tunely! If not, keep working on planning!

## Wednesday, May 31
1. Continue Tunely! Our expectation is that you finish at least through sprint 4 or 5. (If you don't get that far, you should at least read through those directions and look at solutions, because Tunely introduces some ideas about how to do edit/PUT requests.) Sprint 6 is a bonus sprint, and is a great thing to work on if you finish the others.
2. In preparation for starting Project 1 tomorrow, think about 1-2 app ideas that you'd be interested in building. You'll be working in partners, so you won't necessarily build one of the ideas you come up with, but when you meet up with your partner tomorrow morning, you should be able to immediately jump into picking an idea and planning for it.

## Friday, May 26
1. Finish your [Personal API](https://github.com/SF-WDI-LABS/express-personal-api). Make sure it's deployed on Heroku. Submit by adding links to [our Google doc](https://docs.google.com/spreadsheets/d/19baYsQr8BcsPz5E28qp1WYjeLUabz8B26EGnZEHQpmw/edit#gid=0) in addition to [creating a pull request](https://github.com/SF-WDI-LABS/shared_modules/blob/master/how-to/submit-homework.md).
2. To show that you have read the homework wiki, please *message Michelle directly on Slack* with the message "potato".

## Thursday, May 25
1. In preparation for tomorrow, please sign up for a [heroku account](https://signup.heroku.com/?c=70130000001x9jEAAQ), and try to install the [Heroku CLI](https://devcenter.heroku.com/articles/heroku-cli).
1. Finish Sprint 2 of the Book App, and if you have time Sprint 3.

## Wednesday, May 24
1. Work through the examples from the [Mongoose lecture](https://github.com/SF-WDI-LABS/mongoose) that we looked at before lunch, including fully integrating a database into your [Todo App](https://github.com/SF-WDI-LABS/mongoose/tree/master/starter-code).
2. Complete Sprint 1 from the [Mongoose book lab](https://github.com/SF-WDI-LABS/mongoose-books-app), including all of the challenges in #7. As you get started, take the time to read through the existing code and understand how it's working/what it's doing; this is an example of a fully-functional express app. **DO NOT do sprints 2 or 3**; we will talk more about them tomorrow.
3. As a "full-stack" bonus, modify the book schema to add a new property/field to our books: `language`. Make this fully functional: display the language on the HTML page, add that field to the form, and make sure that new books you create get a language saved correctly. (This is a great chance to practice thinking about how data flows through your app, from posting/saving in the database, to being retrieved & updated, to being deleted.)
4. For more practice, you are encouraged to try to build a simple Mongoose/Express application from scratch.

## Friday, May 19 (Weekend Homework)
1. Complete the [Javascript Objects Problem Set](https://github.com/SF-WDI-LABS/js-objects-training) to the best of your ability. Please fork & clone. Prioritize problems 1 & 2. Submit pull request for review by Monday @ 9am.
2. Complete the [Spotify Search](https://github.com/SF-WDI-LABS/spotify-search-lab) Ajax lab. Also fork, clone, submit.

## Wednesday, May 17
1. Finish AND TURN IN your [racing game](https://github.com/sf-wdi-38/project-00). We will be giving you written individual feedback later in the week on this project.

## Tuesday, May 16
1. Please review jQuery DOM [Manipulation](http://api.jquery.com/category/manipulation/) & [Tree Traversal](http://api.jquery.com/category/traversing/tree-traversal/) Methods. You can also read the [lecture notes](https://github.com/SF-WDI-LABS/dom-events-jquery). For a fun challenge, try to "vandalize" the jQuery.com website as you go along (jQuery.com uses jQuery!).

## Monday, May 15
1. You are highly encouraged to revisit the [function](https://github.com/SF-WDI-LABS/js-functions) & [iterator method](https://github.com/SF-WDI-LABS/iterator-methods) lectures from today and try all the examples.
2. If you want an extra challenge and you feel you're ready for it, try to [build-your-own-iterators](https://github.com/SF-WDI-LABS/building-js-iterators-lab) (and make sure to look at the [solutions](https://github.com/SF-WDI-LABS/building-js-iterators-lab/tree/master/solutions)!)

## Friday, May 12
1. Finish AND SUBMIT your [Personal Portfolio](https://github.com/sf-wdi-38/personal-portfolio) by 8am on Monday, making sure to include working JavaScript for your projects. Submit by adding links to [our Google doc](https://docs.google.com/spreadsheets/d/19baYsQr8BcsPz5E28qp1WYjeLUabz8B26EGnZEHQpmw/edit#gid=0) in addition to [creating a pull request](https://github.com/SF-WDI-LABS/shared_modules/blob/master/how-to/submit-homework.md). We will have our first peer code review on Monday morning, so ensure this code is ready to show to others in the class.

## Thursday, May 11
1. Finish the [JS Basics Problem Set](https://github.com/SF-WDI-LABS/problem-set-js-basics). THIS IS DUE by 9am Friday morning. Please submit by creating a pull request with your solution, following [these directions](https://github.com/SF-WDI-LABS/shared_modules/blob/master/how-to/submit-homework.md).
2. Get through [Portfolio P2](https://github.com/sf-wdi-38/personal-portfolio), which means making sure you've added CSS and that your site is live on GitHub.

## Wednesday, May 10
1. Start work on the [JS Basics Problem Set](https://github.com/SF-WDI-LABS/problem-set-js-basics). This is DUE by Friday morning.
2. Complete the [JS Control Flow training](https://github.com/SF-WDI-LABS/js-control-flow-training) that you started yesterday.

## Tuesday, May 9
1. Complete the [JS Data Types training](https://github.com/SF-WDI-LABS/js-data-types-training).
2. Work on the [JS Control Flow training](https://github.com/SF-WDI-LABS/js-control-flow-training). (Don't worry if you don't finish it.)
3. Play with the JS Console & get comfortable declaring variables with `let` and `const` & using them later.

## Monday, May 8
1. Complete Fundamentals check-in on paper. (For once, don't work with anyone else to complete this.)
2. Work on [Portfolio project P1](https://github.com/sf-wdi-38/personal-portfolio).
3. (optional) Look at this [site recreation training](https://github.com/SF-WDI-LABS/site-recreation).