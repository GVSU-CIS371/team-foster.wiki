Do you want learn to send data from your iPhone to your Apple Watch? 

What about from your Apple Watch to your iPhone?

After you follow my tutorial you'll be able to do both!

Introducing the Watch Connectivity framework from Apple!

An event based framework that uses the delegate pattern to handle incoming events. 
As an added bonus offer we'll also talk about how to make this into a reusable singleton! <br>
Complete with it's own barebone example code that's ready for exploring the WatchConnectivity framework.
You can even use it to build your own project off of it!
That's a 3-in-1 for the low price of free!

But wait, there's more!

This tutorial is also packaged with a simple pet management game that shows off the extensibility of the system. Using the Watch Connectivity based connection service from this tutorial, we can keep our Watch up-to-date with the status of our pet from a database that requires an otherwise unsupported API. 

Check out the video instructions below!

[[LINK TO VIDEO]](https://youtu.be/OKpX8erjb5s) <br>

Don't have time to watch the video or want listen to me talk? <br>

Guess that means I need to keep working on my marketing. Keeping it quick then here's a quick rundown of how to use one of Watch Connectivity's most basic features; sending messages. To start, you're going to need to setup a Watch Connectivity session using a WCSession object. Doing this is pretty simple, you'll check that Watch Connectivity is supported, set the delegate to the current calling object, and then activate the session. Since, the devices send a communication to each other when this happens, we'll also need to make a delegate function to run when it gets received. This can be done by defining the session() function with the activationDidCompleteWith parameter. There's some example code that does this below. Also, while you could drop this anywhere but it isn't recommended due to Watch Connectivity being a singleton.

```
let wcs = WCSession.default
wcs.delegate = self
wcs.activate()

func session(_ session: WCSession, activationDidCompleteWith activationState: WCSessionActivationState, error: (any Error)?) {
     if let error = error {print("Activation error: \(error)")}
     print("Session Activated")
}
```

Now with that done, we can add our message sending functionality. We can do this using the sendMessage() function which takes a collection of String keys, and Any values. A quick note though, the Any type doesn't mean literally any. Our data getting passed in still has to conform with Property List (plist) values to be sent. You'll also want to be sure that your session is reachable too. As long as you have that put together though you could do something like the following code. As an additional note, a closure can be passed as a reply handler for the response that comes back.

```
let messages = [
     "event": "alert"
     "message": "this message is true",
     "value": true
]

guard wcs.isReachable() else { return }

// fire-and-forget
wcs.sendMessage(message, replyHandler: nil)

// wait-for-reply
wcs.sendMessage(message, replyHandler: { reply in
     print("sendMessage replyHandler")
     print(reply)
}) 
```

Just like before, we also need to make a delegate function to be our event handler. This will trigger whenever our device receives some communication from its paired partner. Specifically, we need the session() function with the didReceiveMessage parameter to handle our key-value collection. Then inside of there we can decide what to do with our received values. Also, our inclusion of a reply handler will determine whether the function returns a closure or not. The following example takes our key-value collection and then returns a reply using the replyHandler parameter to forward the closure.

```
// without reply
func session(_ session: WCSession, didReceiveMessage message: [String: Any]) -> Void){
     print("MESSAGE DELEGATE")
     print("RECEIVED: ", message)
}

// with reply
func session(_ session: WCSession, didReceiveMessage message: [String: Any], replyHandler: @escaping ([String: Any]) -> Void){
     print("MESSAGE DELEGATE")
     print("RECEIVED: ", message)

     let reply = [
          "event":"reply, 
          "value": "didReceiveMessage session and reply"
     ]

     replyHandler(reply)
}
```

There are other ways to pass information from device to the other like using messageData for objects and transferUserInfo and transferFile but this is the most accessible. Which it is pretty simple, right? If you think so you should really check out the video. It's a more in-depth tutorial on how to use messageData and how to incorporate it into a more flexible connection and communication system for actually any data type... Well as long as it's compliant with Codable. The example that goes with the video is a relatively bare template that you could build your next Watch project from. Finally, in a much larger project you can see how the Watch Connectivity framework can be used to connect an Apple Watch to a shared web service that is otherwise unsupported. 




Documentation References:<br>
-Tutorial <br>
* Video URL - https://youtu.be/OKpX8erjb5s 
* Video Example Code - https://github.com/GVSU-CIS371/team-foster/tree/main/apps/tutorial/WCTut
* Pet Project Presentation Video - https://youtu.be/Vx-9YrfzzAk
* Presentation Slides (the video is better) - https://docs.google.com/presentation/d/1wdoG8GCD7rbQs74r2Wr7ukYxCDS1ch64mishv-AFPeQ/edit?usp=sharing

<br>-Watch Connectivity <br>
* Watch Connectivity - https://developer.apple.com/documentation/WatchConnectivity
* WCSession - https://developer.apple.com/documentation/watchconnectivity/wcsession
* WCSessionDelegate - https://developer.apple.com/documentation/watchconnectivity/wcsessiondelegate

<br>-More Tools <br>
* WidgetKit - https://developer.apple.com/documentation/widgetkit
* Core Location - https://developer.apple.com/documentation/corelocation
* Core Motion - https://developer.apple.com/documentation/coremotion/
* HealthKit - https://developer.apple.com/documentation/healthkit
* SensorKit -https://developer.apple.com/documentation/sensorkit 
