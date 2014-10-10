> [Wiki](Home) ▸ **Getting Started**

## Introduction

This tutorial assumes that you've successfully installed the PhoneRTC plugin, and have working TURN and signaling servers. 

If you didn't, please follow the instructions in the [Installation](/alongubkin/phonertc/wiki/Installation) page.

## Creating Sessions

PhoneRTC's most basic concept is the **Session** - a connection between exactly 2 users. All voice calls, video calls and even group calls work with Sessions. 

To start a new session, you'll first need to create a new `Session` object in _both users_. Here's an example for creating a `Session` object:

    var config = {
        isInitiator: true,
        turn: {
            host: 'turn:turn.example.com:3478',
            username: 'test',
            password: '123'`
        },
        streams: {
            audio: true,
            video: false
        }
    }

    var session = new phonertc.Session(config);

**A brief summary of the config properties:**

 * The `isInitiator` property determines whether or not the current client is the caller or the callee. Basically, if you have two users, one should have `isInitiator = true` and the other should have `isInitiator = false`.

 * The `turn` property represents the details for your TURN server.

 * The `streams.audio` property determines whether or not the current user sends his local audio track (microphone output) to the other user. Same for `streams.video`.

## Session Event Handling

The next step is to handle the Session's events. The first, and the most important event we'll handle is the `sendMessage` event:

    session.on('sendMessage', function (data) { 
        signaling.send(otherUser, data);
    });

The `sendMessage` event is called by PhoneRTC when it wants to send a message to the other client. You don't care about the content of these messages, you just need to provide a way to transmit them. 

Note that `data` is a JSON object. You can use `JSON.stringify` to turn it into a string.

When you receive a new message from the other client, use the `session.receiveMessage` method to notify PhoneRTC. For example:

    signaling.onMessage = function (message) {
        session.receiveMessage(message);
    };

Note that `receiveMessage` accepts a JSON object, not a string. You can use `JSON.parse` to turn the string into an object.

We'll also handle the `answer` and `disconnect` events:

    session.on('answer', function () { 
        console.log('Other client answered!');
    });

    session.on('disconnect', function () { 
        console.log('Other client disconnected!');
    });

## Calling

After we've created a new session, configured it, and handled its events - we can now actually start the call. 

    session.call();

**Note:** The callee (the client with `isInitiator = false`) must use the `call` function **_before_** the caller (the client with `isInitiator = true`).