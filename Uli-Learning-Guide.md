This page is meant to accelerate your understanding of the various components that make up the Uli tech stack. While you might find great joy in reading in depth about each component mentioned here, our goal with writing this document is to help you gain a working knowledge of these components. They are integral part of Uli and knowing how to use them can help you in your journey as an Uli developer.

## ExpressJS
Work through this [getting started guide](https://expressjs.com/en/starter/installing.html) of express.js

## Sequelize 
We use sequelize to work with SQL queries in Javascript. While I find the entire Getting started page to be useful. Just working through the following concepts would be a good start : 
1. [Models](https://sequelize.org/docs/v6/core-concepts/model-basics/)
2. [Associaltions](https://sequelize.org/docs/v6/core-concepts/assocs/)
3. [Migrations](https://sequelize.org/docs/v6/other-topics/migrations/)

## Javascript Bundler
[ParcelJS](https://parceljs.org/) is a software that takes multiple javascript files and combines them into one file that is loaded by our browser extension. This process is called bundling and hence you'll read my references of ParcelJS being a bundler. It does a few more things 

## Browser Extension
Like all of web, browser extensions too are made simply of html, css and javascript files. Though they need to be organized in a certain way thats different from normal websites. It is this convention thats well documented in this [MDN guide](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Anatomy_of_a_WebExtension)

## Docker
We use Docker extensively in our development and production workflows. This [introductory guide](https://docs.docker.com/get-started/) should serve well to learn just enough to get productive on Uli 