# JET-JavaCord

To easily create Discord-Bots you should use JET-JavaCord everytime!
But how to work with JET-JavaCord?

## The JET App-Extension

To access & run the JET-JavaCord-Systems you have to attach the JavaCord Extension onto your active app!

```kotlin
fun main() = runApp("demo") {
   attach(DiscordBotExtension) {
      // extension body
   }
}
```

Inside the function body of the runApp function, you can specify the required and optional variables of the bot!

## The setup

To setup your already existing Bot-Runtime, you have to add some functions...

```kotlin
fun main() = runApp("demo") {

   attachWith(DiscordBotExtension) {

      credentials {
         token = "your-token"
      }

      appearance {

         avatar = BotAvatar(/* a image */)
         displayName = "The Demo-Bot"
         status = ONLINE

         activity {
            name = "the sounds of the demo"
            activityType = LISTENING
         }

      }

      postProcess { }

   }

}
```

These is the most used Bot structure, which you would use, but there are more functions available, to learn them, check out the [documentation](https://thefruxz.github.io/JET/JET-JavaCord/de.jet.javacord.structure/-bot/)!

## Access DiscordApi

Because the system which we are using, JavaCord, uses a DiscordApi object for every action on the API-Side, we also need this object, but where we can get it?
To access the DiscordApi, you have to move your code, which requires this object, inside a `talkDiscord` function, there are 2 possible ways:

```kotlin
   talkDiscord { 
      // 'it' is the DiscordApi object!
   }
   
   withTalkDiscord { 
      // 'this' is the DiscordApi object!
   }
```

The `talkDiscord` function uses a 'it' and the `withTalkDiscord` uses a this, to return the DiscordApi object. With these functions you can easily access the API of JavaCord and use it inside your app! 