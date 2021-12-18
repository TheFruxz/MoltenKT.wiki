# How to start with an app!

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