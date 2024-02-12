# Getting Started with The Pheasant Framework
The Pheasant Framework is a revolutionary framework used for making modern web applications, and it has been designed in order to make the framework as easy to use as possible, while making functionality that makes your web application as powerful as possible.

## Prerequisites
In order to make use of this framework, like every other framework, you will need to know the basics of web development such as HTML and CSS. 

You will need to know either JavaScript or Dart to make use of this framework. 
Dart is still recommended because the framework is originally implemented in the Dart Language, and it will be the language to use if you are planning to make plugins or other third-party packages or libraries to augment the framework.

## Making Your First App
Making your first app is as easy as possible.

If you have the pheasant cli - `pheasant` - installed on your system, simply run the following command and answer the prompts. 
```bash 
pheasant init first-app
```
For this demo app, you can set all responses to "NO", as we will not be making use of any other supporting technology.

Once you have done this, you can go to the entry of the application, which is the `App.phs` file located in the `lib` directory, and clear everything there.

If you do not have the pheasant cli installed, you will have to either install it or configure your project from scratch:
- Add the pheasant package as a dependency to your project
```
dart pub add pheasant
```