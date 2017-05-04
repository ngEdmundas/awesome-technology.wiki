Reactive Programming
* [The Reactive Manifesto](#the-reactive-manifesto)
* [Other Wiki Pages for Reactive Technologies](#other-wiki-pages-for-reactive-technologies)
* [Reactive Programming](#reactive-programming)
* [Functional Reactive Animation](http://conal.net/papers/icfp97/) ([PDF](http://conal.net/papers/icfp97/icfp97.pdf)) 1997, by Conal Elliott (Microsoft) and Paul Hudak (Yale)
* [Reactive programming vs. Reactive systems](https://www.oreilly.com/ideas/reactive-programming-vs-reactive-systems) by Jonas Bonér and Viktor Klang
* [Elm](#elm)
* [ReactiveX](#reactivex)
* [Reactive Streams for JVM](#reactive-streams-for-jvm)
* [Realm](#realm-realm)
* [JavaFX](#javafx)

***

## [The Reactive Manifesto](http://www.reactivemanifesto.org/)

***

### Other Wiki Pages for Reactive Technologies
* [ReactJS](https://github.com/ngEdmundas/awesome-technology/wiki/ReactJS)
  + [Redux](https://github.com/ngEdmundas/awesome-technology/wiki/Redux)
  + [React Native](https://github.com/ngEdmundas/awesome-technology/wiki/React-Native)
* [Cycle.js](https://github.com/ngEdmundas/awesome-technology/wiki/Cycle.js)
* [GraphQL](https://github.com/ngEdmundas/awesome-technology/wiki/GraphQL)

***

### Reactive Programming
* [Awesome FRP JS](https://github.com/stoeffel/awesome-frp-js)
* [The introduction to Reactive Programming you've been missing](https://gist.github.com/staltz/868e7e9bc2a7b8c1f754) by André Staltz
* [Introduction to Reactive Programming](https://egghead.io/series/introduction-to-reactive-programming) on Egghead.io - by André Staltz
* [Why Reactive?](https://www.oreilly.com/learning/why-reactive)
* [Reactive Apps with Model-View-Intent - Part 1 - Model](http://hannesdorfmann.com/android/mosby3-mvi-1)
* [Reactive Streams](http://reactive-streams.org/)
  - [on GitHub](https://github.com/reactive-streams/reactive-streams-jvm)
* [Bacon.js](https://baconjs.github.io/)
  - [on GitHub](https://github.com/baconjs/bacon.js)
* [Akka.io](http://akka.io/)
  - [Akka Main in Java](https://www.lightbend.com/activator/template/akka-sample-main-java)
  - [Developing Reactive microservices](https://www.oreilly.com/learning/developing-reactive-microservices)
* [Project Reactor](http://projectreactor.io/)
  - [Ready your Java 8 Reactive apps now, Reactor 3.0 GA is out !](https://spring.io/blog/2016/09/27/ready-your-java-8-reactive-apps-now-reactor-3-0-ga-is-out)
* [Things I Wish I Knew When I Started Building Reactive Systems](https://www.reactivesystems.eu/2017/01/31/things-i-wish-i-knew-when-i-started-building-reactive-systems.html)
  - When you build a Reactive System
    1. You’re going to use sub-thread level concurrency
    2. You want to use asynchronous I/O. If you can’t, at least isolate any synchronous I/O (JDBC) from the rest.
    3. You don’t want to use distributed transactions, they’re fragile, they’re points of contention.
    4. You don’t want to use an application server.

***

### [Elm](http://elm-lang.org/)
* [Awesome Elm](https://github.com/isRuslan/awesome-elm)
* Introduction Into Elm
  - [Part 1: Getting Started For The Absolute Beginner](https://medium.com/javascript-inside/introduction-into-elm-77512c6c0baf)
* Elm Architecture for React - An Experiment in React App Architecture
  - [(Part 1)](https://medium.com/javascript-inside/elm-architecture-for-react-951b383fcd65)
  - [(Part 2)](https://medium.com/javascript-inside/elm-architecture-for-react-part-2-73e73d9a6a89)
* [The Elm Architecture](https://github.com/evancz/elm-architecture-tutorial)
* [Elm Discuss](https://groups.google.com/forum/#!forum/elm-discuss)
* [Why Elm is Going to Change the World](https://hackernoon.com/why-elm-is-going-to-change-the-world-f5a6c693b2ca)
* [Why I think Elm is the Future of Front End Development](https://medium.com/@rgoomar/why-i-think-elm-is-the-future-of-front-end-development-21e9b091fa05)
* [Elm and Phoenix/Elixir in Production for France TV](http://vincent.jousse.org/en/tech/elm-phoenix-elixir-production/)
* [Make Your Web Front-end Reliable with Elm](https://www.toptal.com/front-end/make-web-front-end-reliable-with-elm)
* Elm by [James Kolce](https://jameskolce.com/) [@jameskolce](https://twitter.com/jameskolce) [GitHub](https://github.com/jameskolce)
  - Part 1: [Why Elm? (And How To Get Started With It)](https://css-tricks.com/elm-get-started/)
  - Part 2: [Introduction to The Elm Architecture and How to Build our First Application](https://css-tricks.com/introduction-elm-architecture-build-first-application/)

***

### [ReactiveX](http://reactivex.io/)
* [Intro](http://reactivex.io/intro.html)
* [RxJS](https://github.com/Reactive-Extensions/RxJS)
  - [Awesome RxJS](https://github.com/ichpuchtli/awesome-rxjs)
  - [Understanding Reactive Programming and RxJS](https://auth0.com/blog/understanding-reactive-programming-and-rxjs)
* [RxJava](https://github.com/ReactiveX/RxJava)
  - [RxJava2: An Early Preview](https://medium.com/@theMikhail/rxjava2-an-early-preview-5b05de46b07)
    + [JavaDoc](http://reactivex.io/RxJava/2.x/javadoc/)
    + [What's Different in 2.0](https://github.com/ReactiveX/RxJava/wiki/What%27s-different-in-2.0)
    + [Exploring RxJava 2 for Android](https://realm.io/news/gotocph-jake-wharton-exploring-rxjava2-android/) - 2016-11-30 at [GOTO Copenehagen 2016](https://gotocon.com/cph-2016/)
      * [on YouTube](https://www.youtube.com/watch?v=htIXKI5gOQU)
  - [Awesome RxJava](https://github.com/lzyzsd/Awesome-RxJava) | [Awesome RxJava](https://github.com/eleventigers/awesome-rxjava)
  - [Wiki](https://github.com/ReactiveX/RxJava/wiki)
  - https://app.pluralsight.com/library/courses/reactive-programming-java-8-rxjava
  - https://medium.com/fuzz/howdy-rxjava-8f40fef88181
  - [RxJava by Example](https://www.infoq.com/articles/rxjava-by-example)
  - [Reactive Programming with RxAndroid](http://www.androidauthority.com/reactive-programming-with-rxandroid-711104/)
  - [LCE: Modeling Data Loading in RxJava](https://tech.instacart.com/lce-modeling-data-loading-in-rxjava-b798ac98d80) by [Laimonas Turauskas](https://tech.instacart.com/@ThatLime)

***

### [Reactive Streams](http://www.reactive-streams.org/) for JVM
* [on GitHub](https://github.com/reactive-streams/reactive-streams-jvm)
* [Specification](https://github.com/reactive-streams/reactive-streams-jvm#specification)
* [Java API docs](http://www.reactive-streams.org/reactive-streams-1.0.0-javadoc/)
* [Example unicast](https://github.com/reactive-streams/reactive-streams-jvm/tree/v1.0.0/examples/src/main/java/org/reactivestreams/example/unicast)
  - [Examples JavaDoc](http://www.reactive-streams.org/reactive-streams-examples-1.0.0-javadoc/)
* [Reactive-streams.io](http://reactive-streams.io/) (still not implemented)
  - [Original issue](https://github.com/reactive-streams/reactive-streams-io/issues/1)

***

### [Realm](https://realm.io/) [@realm](https://twitter.com/realm)
* [Realm Mobile Platform](https://realm.io/products/realm-mobile-platform)
* [Realm Mobile Database](https://realm.io/products/realm-mobile-database)
  - Swift, Objective-C, Java, Xamarin, React Native, Node.js
  - [The First Object Database for Node: Introducing Realm Node.js](https://realm.io/news/first-object-database-realm-node-js-server/) - 2016-11-16
    + [Demo](https://github.com/realm/realm-js/tree/master/examples/NodeInterprocess)
* [Docs](https://realm.io/docs/)
* [Exploring Realm after 6 years with Core Data](https://medium.com/@ishabazz/exploring-realm-after-6-years-with-core-data-fc48a8a26605)

***

### JavaFX
* Building Reactive Apps on JavaFX by Tyler Coles @JavaDocMD
  - [Part I](http://javadocmd.com/blog/reactive-javafx/)
  - [Part II](http://javadocmd.com/blog/reactive-javafx-part-2/)
* [Reactive programming with JavaFX](http://www.adam-bien.com/roller/abien/entry/reactive_programming_with_javafx) by Adam Bien
* [ReactFX](https://github.com/TomasMikula/ReactFX)
* [RxJavaFX](https://github.com/ReactiveX/RxJavaFX)
  - [Using @RxJava to bind #JavaFX ObservableList<R> to an ObservableList<T> with live transformations between them](https://github.com/ReactiveX/RxJavaFX/issues/46#issuecomment-272519090)

***