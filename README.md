# Task Manager Fullstack

Fullstack task management application built with React, Node.js, Express, and Webpack. It is configured with webpack-dev-server, ESLint, Prettier, and Babel.

- [Task Manager Fullstack](#task-manager-fullstack)
  - [Introduction](#introduction)
    - [Development Mode](#development-mode)
    - [Production Mode](#production-mode)
  - [Quick Start](#quick-start)
  - [Documentation](#documentation)
    - [Folder Structure](#folder-structure)
    - [Babel](#babel)
    - [ESLint](#eslint)
    - [Webpack](#webpack)
    - [Webpack Dev Server](#webpack-dev-server)
    - [Nodemon](#nodemon)
    - [Express](#express)
    - [Concurrently](#concurrently)
  - [Technologies Used](#technologies-used)
  - [Features](#features)
  - [License](#license)

## Introduction

This is a fullstack application built with [React](https://reactjs.org/) on the frontend and [Node.js](https://nodejs.org/en/) with [Express](https://expressjs.com/) on the backend. The client-side code is written in React and the backend API is implemented using Express. The application is configured with [Airbnb's ESLint rules](https://github.com/airbnb/javascript) and formatted using [Prettier](https://prettier.io/).

### Development Mode

In development mode, two servers run simultaneously. The frontend code is served by the [webpack dev server](https://webpack.js.org/configuration/dev-server/), which provides hot and live reloading. The server-side Express code is run by a Node.js server using [Nodemon](https://nodemon.io/), which automatically restarts the server whenever the server-side code changes.

### Production Mode

In production mode, only a single server runs. All client-side code is bundled into static files by Webpack and served by the Node.js/Express application.

## Quick Start

```bash
# Clone the repository
git clone [your-repository-url]

# Go into the directory
cd task-manager-fullstack

# Install dependencies
npm install

# Start development environment
npm run dev

# Build for production
npm run build

# Start production server
npm start
Documentation
Folder Structure
All source code lives inside the src directory. Inside src, there are client and server directories. All frontend code (React, CSS, JS, and any other assets) is in the client directory. Backend Node.js/Express code is in the server directory.

Babel
Babel helps us write code using the latest JavaScript features. If an environment does not support certain features natively, Babel compiles them down to a supported version. It also converts JSX to JavaScript.

The .babelrc file describes the Babel configuration:

javascript
Copy
{
  "presets": ["env", "react"]
}
Babel requires plugins to perform transformations. Presets are pre-defined sets of plugins. The env preset enables babel-preset-es2015, babel-preset-es2016, and babel-preset-es2017 and compiles them down to ES5. The react preset enables JSX syntax and converts it to JavaScript.

ESLint
ESLint is a pluggable and configurable linter tool for identifying and reporting on patterns in JavaScript.

The .eslintrc.json file describes the ESLint configuration:

javascript
Copy
{
  "extends": ["airbnb"],
  "env": {
    "browser": true,
    "node": true
  },
  "rules": {
    "no-console": "off",
    "comma-dangle": "off",
    "react/jsx-filename-extension": "off"
  }
}
This project uses the Airbnb JavaScript Style Guide. Since we write both client-side (browser) and server-side (Node.js) code, the env is set to browser and node. Some rules such as no-console, comma-dangle, and react/jsx-filename-extension are overridden to better fit this project.

Webpack
Webpack is a module bundler. Its main purpose is to bundle JavaScript files for use in the browser.

The webpack.config.js file contains the Webpack configuration:

javascript
Copy
const path = require("path");
const HtmlWebpackPlugin = require("html-webpack-plugin");
const CleanWebpackPlugin = require("clean-webpack-plugin");

const outputDirectory = "dist";

module.exports = {
  entry: ["babel-polyfill", "./src/client/index.js"],
  output: {
    path: path.join(__dirname, outputDirectory),
    filename: "bundle.js"
  },
  module: {
    rules: [
      {
        test: /\.js$/,
        exclude: /node_modules/,
        use: {
          loader: "babel-loader"
        }
      },
      {
        test: /\.css$/,
        use: ["style-loader", "css-loader"]
      },
      {
        test: /\.(png|woff|woff2|eot|ttf|svg)$/,
        loader: "url-loader?limit=100000"
      }
    ]
  },
  devServer: {
    port: 3000,
    open: true,
    proxy: {
      "/api": "http://localhost:8080"
    }
  },
  plugins: [
    new CleanWebpackPlugin([outputDirectory]),
    new HtmlWebpackPlugin({
      template: "./public/index.html",
      favicon: "./public/favicon.ico"
    })
  ]
};
entry: ./src/client/index.js is the main entry point where the application starts and Webpack begins bundling. babel-polyfill is added to support async/await.
output path and filename: target directory and file name for the bundled output.
module loaders: Transformations applied to the source code. All .js files are passed through babel-loader to transform JSX into JavaScript. CSS files are processed by css-loader and style-loader. Fonts and images are loaded via url-loader.
devServer: Configuration for webpack-dev-server described below.
plugins: clean-webpack-plugin removes the build folder(s) before building. html-webpack-plugin simplifies creating HTML files that serve the Webpack bundles, loading the template (public/index.html) and injecting the generated bundle.
Webpack Dev Server
Webpack dev server is used together with Webpack. It provides a development server with live reloading for client-side code and is intended for development only.

The devServer section in webpack.config.js:

javascript
Copy
devServer: {
  port: 3000,
  open: true,
  proxy: {
    "/api": "http://localhost:8080"
  }
}
port tells the dev server to listen on port 3000.
When open is true, it automatically opens the home page on startup.
proxy is useful when there is a separate backend API server and we want to send API requests under the same domain. In this project, API requests are proxied to the Node.js/Express backend.
Nodemon
Nodemon is a utility that monitors for changes in server-side source code and automatically restarts the server. It is used only in development.

The nodemon.json file contains the Nodemon configuration:

javascript
Copy
{
  "watch": ["src/server/"]
}
It tells Nodemon to watch files in the src/server directory. Nodemon restarts the Node.js server whenever a file in that directory changes.

Express
Express is a web application framework for Node.js and is used to build the backend APIs.

src/server/index.js is the entry point for the server application:

javascript
Copy
const express = require("express");
const os = require("os");

const app = express();

app.use(express.static("dist"));
app.get("/api/getUsername", (req, res) =>
  res.send({ username: os.userInfo().username })
);
app.listen(8080, () => console.log("Listening on port 8080!"));
This starts a server listening on port 8080. The app responds with { username: <username> } for requests to /api/getUsername, and serves static files from the dist directory.

Concurrently
Concurrently is used to run multiple commands at the same time. In this project, it runs the Webpack dev server and the Node.js backend server concurrently during development.

Example npm scripts:

javascript
Copy
"client": "webpack-dev-server --mode development --devtool inline-source-map --hot",
"server": "nodemon src/server/index.js",
"dev": "concurrently \"npm run server\" \"npm run client\""
Technologies Used
Frontend: React, HTML5, CSS3, JavaScript (ES6+)
Backend: Node.js, Express.js
Build Tools: Webpack, Babel
Dev Tools: ESLint, Prettier, Nodemon, Concurrently
Other: Responsive Design, REST API
Features
Task management with CRUD operations
Responsive and modern UI
RESTful API
Hot reload in development
Optimized production build