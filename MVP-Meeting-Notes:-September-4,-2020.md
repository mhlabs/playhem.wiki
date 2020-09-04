# High level Architecture

![arch](https://github.com/mhlabs/playhem/blob/master/playhem.png)

## playhem-core
* Common component for all integrations such as slack, web etc. 
* Cognito user pool, database, statistics etc.

## playhem-slack
* Is a frontend-like component.
* Slack app, slash commands, API GW, Lambda, EventBridge.

## playhem-web
* Frontend web component
* Website

## playhem-app
* Mobile apps

# Tech Specifications
* NodeJS

# Roadmap
* Initial version is to enable playhem-slack and playhem-core. Web & App will be taken up after that.
* Package the product and make it available via Serverless Application Repository.