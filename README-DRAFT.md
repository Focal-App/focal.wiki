![Imgur](https://i.imgur.com/zKCEzXz.png)
# [Focal](https://focal--app.herokuapp.com)
Focal is a workflow and client management tool for wedding photographers. The project is built in React and works with a [Elixir/Phoenix API](https://github.com/Focal-App/focal-api).

Note that the project is hosted on Heroku free-plan which has slow spin up times. Please give it a few seconds to load.

### Features
* Google Authentication
* Create & Update Client Information
* Create & Update Client Packages
* Create & Update Client Events
* Auto Generated Workflows Tied to Client Packages with Todo-style Task Completion.
* All Clients View with a List of the Current Task for All Clients

### Feature Walkthroughs
* [Creating New Client](https://youtu.be/S4hFWrvEMEs)
* [Updating Client Information]()
* [Creating Client Packages and Workflows]()
* [Creating & Updating Client Events]()
* [Updating Client Packages to Remove Events and Workflows]()
* [Toggling Task Completion in Client Workflows]()

# Local Development Setup
```
git clone https://github.com/Focal-App/focal.git
cd focal
npm install
npm start // in one terminal
npm test // in a second terminal
```
#### Deploying Master
```
git push heroku master --force
```

#### Deploying Non-Master branch
```
git push origin/<branch name>:master --force
```