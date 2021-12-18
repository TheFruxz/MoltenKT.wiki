# How to start with an new app!

Hey!
First in my, every Kotlin & Java program requires a main function, so this is the first thing you have to create:

```kotlin
fun main(args: Array<String>) {
    println("Hello, world!")
}
```

After you did that, you have an 'Hello, world!' in your console.
But you want a JET-App, so you have to change something:

```kotlin
fun main() = runApp("demo") {
	
}
```

Now you see, that you have to add a 'runApp' function, which is a function, which is called by the JET-App.

Inside the runApp function is a string called 'demo', which is the name and identity of your app.

After the function a curly brace is opened, which is the body of your app, inside this you can
access the JET-App-API, which is the API of the JET-App and attach Extensions.

This is the start of every app running on the JET platform!

# Running extensions in apps

Your app can run several extensions defined inside JET and also defined outside of JET.

You can easily use the attach function inside the body of your application, to attach an extension to the app.

The function body from the attach function is defined by the extension, so you can interact with the extension and use
it properly.

## Example

```kotlin
fun main() = runApp("demo") {
   attach(YourExtension) {
      // ...
   }
}
```

This is a simple example of how to attach an extension to your app, but we already have some exciting extensions inside
JET. Let's try out the JavaCord extension, to create our own Discord-Bot!

```kotlin
fun main() = runApp("demo") {
   attach(DiscordBotExtension) {

      credentials {
         token = "your-token"
         }

      appearance {

         displayName = "JavaCord-Bot"
         status = ONLINE

         activity {
            name = "JET-JavaCord"
            activityType = STREAMING
            streamingUrl = url("https://www.youtube.com/watch?v=ow5kdhDa_pk")
         }

      }

      preProcess { println("PreProcess") }

      preSetup { println("PreSetup") }

      preLogin { println("PreLogin") }

      postLogin { println("PostLogin") }

      postProcess { println("PostProcess") }

   }

}
```

Everything inside the curly braces after the attach function is the body of the extension.
Every function inside that body is here, to setup the discord bot, running on our server.

This was a short example, how to attach an extension to your app.