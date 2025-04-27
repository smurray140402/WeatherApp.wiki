# 🌦️ WeatherApp User Guide
Welcome to the WeatherApp! This guide will help you set up, run, and understand the app.
## 📋 Table of Contents
[Introduction](https://github.com/smurray140402/WeatherApp/wiki/_new#introduction)

[Installation](https://github.com/smurray140402/WeatherApp/wiki/_new#installation)

[Running the App](https://github.com/smurray140402/WeatherApp/wiki/_new#running-the-app)

[Production Build](https://github.com/smurray140402/WeatherApp/wiki/_new#production-build)

[Testing the PWA](https://github.com/smurray140402/WeatherApp/wiki/_new#testing-the-pwa)

## 🌟 Introduction
WeatherApp is a cross-platform mobile and web app built with Angular and Ionic. It fetches and displays weather data, making it easy to stay updated wherever you are!

## 🛠️ Installation
Make sure you have installed:

Node.js, Ionic CLI and Angular CLI

Then clone the repository: <br>
`git clone https://github.com/smurray140402/WeatherApp.git`<br>
`cd WeatherApp`<br>
`npm install`

## ▶️ Running the App
Start the app locally: <br>
`ionic serve` <br>
This will open it in your default browser at http://localhost:8100/.

## 🏗️ Production Build
Create a production build:<br>
`npx ng build --configuration=production`

## 🧪 Testing the PWA
To test the PWA locally, serve the production build using a static file server: <br>
`npm i -g http-server npx `<br>
`http-server www -p 8080 `<br>
The application will be available at http://localhost:8080.
