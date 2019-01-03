## Overview
HoneyDos - Web 

API Backend & Web Desktop/Mobile Client

  HoneyDo.Web
    - ties into infrastructure and Domain as the entry point

    Program.cs 
      - Functions that we can consume, it's the entry to the API and serves the web client. It is only run once on start, kicks off the web server (Kestrel)

    Startup.cs
      - Dotnet core runs through the startup to configure the services and the application itself
        - Services first, like HTTP Accessor to get the request context
        - Adding MVC (from template)
        - Context Options from Infrastructure (JwtKey, ConnectionString, etc)
        - Add Auth details (JwtToken)
        - `_configuration` contains env vars
    
    Controllers
      - TodoController.cs
        - How the clientapp/web uses the Todo
        - `Task` is making the function async
        - Task<IActionResult> allows us to return 204 which is success, no content
          - Look at `Controller` parent class for methods that return `IActionResult`
        - Route has the Authorize which requires the JwtToken to be present and authenticate to consume endpoints
          - this can be done at a controller or an endpoint level
        - dotnet does constructor-based dependency injection
          - We ask for IRepository and IAccountAccessor in Todo Controller constructor and it pulls out the implementation added in `Startup.cs`
        - [Http{Get | Post | Delete | Put}] maps a function to an given URL route making an endpoint
          - [HttpPut ("{id}/complete"), HttpDelete("{id}/complete")] Takes a route of /{id}/complete to put and delete.
            - If it is PUT and there is no value, then we have a BadRequest.
    
    Models
      TodoCreateFormModel.cs
        - The data model used in TodoController to create a Todo

      - TokenController.cs
        - used for registering and generating tokens
        - /api/token/test-token
          Can use this route ONLY in development to get a token for a user to mimic them
        - Environment (Development) only and if it's different, it returns a 404

    ClientApp
      - Javascript (nodejs) Create-React-App that uses React-scripts
      
      Contexts
        - FetchContext.tsx
          Gets the JwtToken from the app and uses that

    Services
      - AccountAccessor.cs
        Pulls out the JwtToken (line 30), dotnet does it. It strips it out so that we can consume it.
        - JtiClaim is the "id" which is the Guid and then we can find the account and returns the account

    Properties
      - launchsettings.json is only used by visual studio

  HoneyDo.Infrastructure

    - Database connections
    - HoneyDoContext.cs is dependant on PostgreSQL (Npgsql, does the heavy lifting)
    - _connectionString is where it connects to the database, we set up for docker automatically or in production (it uses heroku envvar)
    - IOptions used for delivering options to injected services (Look for input <Class> name)
    Context
      - ContextRepository.cs implements the IRepository. Combines the repository with the context (database - DbSet<tables>) and we have the implementation of IRepository
        - It implements the Task Add<T task>() function, Find, etc. It's the details of what's happening under the hood.
        - Find has the spec.BuildSpecification() the expression LINQ and FirstOrDefaultAsync().

  HoneyDo.Test
    - Unit Tests for dotnet

  HoneyDo.Domain

    Entities (Classes and Data structures)
      - Todo.cs
        Takes a name for the task and an Account class for the owner
        *- Should change Todo to "Task"
        Protected classes that are the data for the file
        Obsolete["System constructor"] is to warn the user that that method is obsolete
      - Account.cs
        Takes a name and pairs it to the Account parameter "name"
      - To Add an entity, create it, and new a line to HoneyDoContext.cs and Startup.cs to match the others.
        - Run the database migration and then update the database and we have a table.

    Interfaces
      - IRepository.cs
        Our domain doesn't care how it saves the Task or the Account. It tells the interface to save and the interface takes care of it
        It works to add an item, update the item, remove it, find <Task>, and query <List<Task>>
      - ISpecification.cs
        Infrastructure -> uses this ISpecifications on <Account> which takes a Guid and return bool (javascript filter)
        We don't need to worry about it, as the Expression does it and the ORM translates it for the database
        LINQ uses >> Arrow syntax, which is this similar to ES6 arrow syntax

  HoneyDo.sln
    dotnet CLI manager solutions, templates, and such for updating the project

  Insomnia.json
    Client to help us debug backend without frontend, these are saved calls

  package.json, package-lock.json, nodemon.json
    Javascript (nodejs) file to help us watch the project and run both the backend dotnet server and nodejs React ClientApp

  test.sh
    Runs the test for travisCI

  init.sh
    Initializes the project for new installs
  

HoneyDos Web - Desktop Frontend (ReactJs, Node, create-react-app, react-scripts)
  create-react-app - CLI to set up default react application with a template

  HoneyDo.Web

    ClientApp
      - All these folders/files are compiled into a couple of files and minified for less data transmission and speed

      node_modules
        - The nodejs modules

      public
        - Public facing folder, index.html to start the react app to hook to the DOM

      src
        - Where files are located for react

        components
          Tasks
            - List.tsx - TasksList Class
              Interface TaskListProps
                - Properties that are passed to TasksList
              Const TasksList - Function Component (not class) - Also Stateless
                TaskListProps is the Type (defined in the Interface)

          Tasks
            - Form.tsx
              Inteface TaskFormProps
                - classes( [key: value]) essentially a object type

      package.json
        - The Node/NPM guts that has all the modules being used, the node scripts like `npm run start`.
        `start` - removes ./build and re-compiles/minifies the app and then runs it
        `lint` - looks at code linting and checks it/fixes it
        `styleguide` - Static page to look at components at a whole
        `husky` - Checks that the commit is linted before it commits

      tsconfig.json
        - Typescript configuration
        All javascript is typescript, but not the otherway around. Typescript gets compiled down into javascript.
        It allows us to have types and do typechecking with it.

      eslintrc.json
        - Eslint configuration (handled by react-scripts)

      .prettierrc
        - Prettier setup, set to be standard

      .prettierignore
        - Can ignore specified files for prettier

