#              Advance Software Engineering, Course 5551 Lab Assignment 2
                                     Weather-App 
> # NagaBabu Chilkuri(class id = 4) 

> # Bharani Yellanki(class id = 27)

## Table of Contents: 
* ### Introduction
* ### App Components
* ### Output

## Introduction :
The aim is to create a single page application using HTML5, CSS3, Bootstrap, Angular 7 and AJAX. The city whose climate is to be known is given as the input and the weather details such as temperature, humidity and pressure are displayed as the output.

## HTML/CSS3:

HTML (the Hypertext Markup Language) and CSS (Cascading Style Sheets) are two of the core technologies for building Web pages. HTML provides the structure of the page, CSS the (visual and aural) layout, for a variety of devices. Along with graphics and scripting, HTML and CSS are the basis of building Web pages and Web Applications

## BootStrap:

Bootstrap is an open source toolkit for developing with HTML, CSS, and JS. Quickly prototype your ideas or build your entire app with our Sass variables and mixins, responsive grid system, extensive prebuilt components, and powerful plugins built on jQuery


## JsLint:

JSLint, The JavaScript Code Quality Tool. This file allows JSLint to be run from a web browser. It can accept a source program and analyze it without sending it over the network.

## Angular 7:

Angular is a JavaScript framework which makes you able to create reactive Single Page Applications (SPAs). This is a leading front-end development framework which is regularly updated by Angular team of Google. Angular 7 is completely based on components. It consists of several components forming a tree structure with parent and child components.

## Angular 7 Components:


The most basic building block of your Angular 7 application (and this is a concept that's not new) is the component. A component consists of three primary elements:

* The HTML template
* The logic
* The styling (CSS, Sass, Stylus, etc..)

## Weather App Components:
Here in this app consists of 3 components which are : 

* Header Component
* Weather Component
* Forecast Component

Here below screenshots shows all the components presented in the node module


![App Components](https://github.com/Nagu34/C5551_lab_assignments/blob/master/Lab-2/Documentation/appmodules.PNG)

Header Component is like the home page of the weather app in which routing is enabled to navigate to next pages which redirect to the other components.

Header component:

![Header component](https://github.com/Nagu34/C5551_lab_assignments/blob/master/Lab-2/Documentation/output2.PNG)

Routing:

From the header component, routing is made to navigate to weather or forecast components. Here below screenshots provide the routing is enabled to the components.

![Routing](https://github.com/Nagu34/C5551_lab_assignments/blob/master/Lab-2/Documentation/routing.PNG)

In Weather Component, the climate of a city can be checked by giving the city name as the input. An API call will be made to Openweathermap to get the weather information.

![API Call](https://github.com/Nagu34/C5551_lab_assignments/blob/master/Lab-2/Documentation/apicall.PNG)

Output:

Here in this output is basic html and css page which shows the details of entered city weather and basic weather information like temperatures, humidity, pressure and basic description type of weather.


![Output of weather API](https://github.com/Nagu34/C5551_lab_assignments/blob/master/Lab-2/Documentation/output3.PNG)

On clicking Submit:
 
Here below onSubmit button gets the api call to the open weather website with api key gets the details with given city.


![](https://github.com/Nagu34/C5551_lab_assignments/blob/master/Lab-2/Documentation/weathersubmit.PNG)

Forecast Component:

In header component we created two components to navigate one is weather component which is current component and other one is forecast component which is navigated to that page when the button is clicked. In forecast page gives the basic the weather details of next few days.

### Output:

![](https://github.com/Nagu34/C5551_lab_assignments/blob/master/Lab-2/Documentation/output2.PNG)

![](https://github.com/Nagu34/C5551_lab_assignments/blob/master/Lab-2/Documentation/output1.PNG)

