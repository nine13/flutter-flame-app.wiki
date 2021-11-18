## 1. Dart 
* Dart is an open-source, purely object-oriented, optionally types, and a class-based programming language. It was released by two Google engineers in November of 2013.
* It has excellent support for functional and reactive programming.
* Key things about Dart: 
   * flexible - you can write code and run it anywhere 
   * open source - no need to worry about licensing issues
   * easy to learn - simple syntax, strongly statically typed, and supports type interference. This will auto-detect data types. 
   * great tooling support - Introduction and tutorials for beginners in very solid and easy to follow. Great documentation at dart.dev. Very compatible with JavaScript. Almost zero friction between Dart and any other language. Almost every IDE supports Dart - heavy or light. (add examples here) Compiles fast and concise. Faster than Java, C, and JavaScript. Type-safe and complied with both AOT (ahead of time) and JIT (just-in-time) compilers.
   * used by Flutter - allows for hot reload using JIT compilation it is backed by Google.
   * By using Dart with Flutter you can write apps for cross-platform. You can run your code on both Andriod and iOS, similarly to React Native. 
   * Google created Flutter to replace Facebook's React Native. 
   * Used by companies like Adobe, MailChimp, JetBrains are using Dart in production
   * Quickly replacing the need for other bloated languages. 

## 1. Flutter
* Flutter is Google's cross-platform User Interface toolkit that allows for easy crafting of applications across mobile, web, and desktop from one single codebase. 
* The Flutter tool is written in Dart.
* It allows the user to reuse the code across operating systems such as iOS and Android, while also allowing applications to interface directly with underlying platform services. 
* Flutter works with existing code, is used by developers and organizations around the world, and is free and open source. 
* The nice thing about Flutter is that technically it is designed for the frontend. There is no "default" backend for a Flutter application. Backendless was among the first no-code/low-code backend services to support a Flutter frontend. 

## 2. Backendless SDK for Flutter
* We are using an extra SDK package that works amazing with Flutter, it is called the Backendless SDK for Flutter. This provides everything a Flutter backend needs such as real-time database, user management, push notifications, Codeless logic, and much more. 
* There is a Backendless database that comes with this SDK that we are going to look into. This gives you a real-time update as you go by incorporating the API for the tables that you create. 
* If we want to go live with GooglePlay or the AppStore we can use the SDKs the Backendless has to establish a live maintained connection to their real-time servers.
* Direct access to their product training manager who can help with any questions.

## 3. Realtime Database
* By using Firebase Realtime Database, we will be able to allow the application to display up-to-date data without any additional user actions (such as pull to refresh) or requiring any additional requests to the server. 
* There are three main events that keep the client-side of the app synchronized with the server data:
   1. create - which is an event that is delivered to the client app when a new object is created on the server
   2. update - this event happens when an existing object is changed on the server such as high scores of new users playing
   3. delete - this event is called when an object is deleted on the server
* We are using the DB for a user to enter their username and store their high scores. 

## 4. Dependencies & Extra Packages
* When creating apps with Flutter you have to include dependencies for different packages or SDKs that you want to include. 
* Some of the main ones that we are using are 
   * Flame
   * Firebase Realtime DB
   * Backendless
   * Json
   * socket.io
   * hummingbird

## 5. Explain our stack
* Flutter SDK works like React Native
* Dart
* Flutter
* Node JS
* Firebase Realtime DB

## 6. Using VSCode with Dart/Flutter
* VSCode with Dart/Flutter
   * pubspec.yaml - Flutter file adding any dependencies, extra SDKs, plugins, images, etc you are using in the project will be updated here

## 7. Hosting

## 8. Project Management
* GihHub for project management. 
   * wiki for notes
* VSCode Live Sharing to work on the code together as well as communicate via the live voice call option
   * helpful for weekends / break 

