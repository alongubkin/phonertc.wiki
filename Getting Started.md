> [Wiki](Home) ▸ **Getting Started**

This tutorial assumes that you've successfully installed the PhoneRTC plugin, and have working TURN and signaling servers. 

If you don't, please follow the instructions in the [Installation](/alongubkin/phonertc/wiki/Installation) page.

## Introduction

PhoneRTC's most basic concept is the **Session** - a connection between exactly 2 users. All voice calls, video calls and even group calls work with Sessions. 

Here's an example for initializing a new session:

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