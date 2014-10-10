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
