> [Wiki](Home) ▸ **API Reference**

Everything in PhoneRTC is scoped under the `phonertc` namespace.

## Core

<a name="setVideoView" href="#setVideoView">#</a> **setVideoView**(<i>config</i>)

Create or update the video view based on the `config` parameters. The `config` parameter is an object with the following properties:

 * `container` (DOMElement) - The DOM element of the container. Should be a square with fixed width and height.
 * `local` (object) - Represents the details of the local video view. Has 2 array properties: `position` and `size`. Each array has 2 number items that represents left or width and top or height respectively. Optional. 
 * `camera` (String) - Determines which camera to use. Has 2 optional value, `Front` for front camera and `Back` for back camera. Optional. 

<a name="hideVideoView" href="#hideVideoView">#</a> **hideVideoView**()

Hide the video view.

<a name="showVideoView" href="#showVideoView">#</a> **showVideoView**()

Show the video view. Note that the video view is visible by default, you only need to call this method if you want to show the video after hiding it with [hideVideoView](#hideVideoView).

## Session

A session represents a connection between 2 users.

<a name="session_constructor" href="#session_constructor">#</a> **Session**(<i>config</i>)

Construct a new Session based on the `config` parameter. The `config` parameter is an object with the following properties:

 * `isInitiator` (boolean) - Determines whether or not this session sends the WebRTC offer.
 * `turn` (object) - Represents the details of the TURN server. Has 3 string properties: `host`, `username` and `password`.
 * `streams` (object) - Represents which tracks will be sent. Has 2 boolean properties: `audio`, `video`.

<a name="on" href="#on">#</a> Session.**on**(<i>eventName, fn</i>)

Attach an event handler function for one or more events to the session. The available events are:

 * `sendMessage` - When PhoneRTC wants to send a message to the peer
 * `answer` - When the connection has successfully established
 * `disconnect` - When one side ends the session

<a name="off" href="#off">#</a> Session.**off**(<i>eventName, fn</i>)

Remove an event handler.

<a name="receiveMessage" href="#receiveMessage">#</a> Session.**receiveMessage**(data)

Handle a message that was sent by the session peer. `data` must be an object.

<a name="call" href="#call">#</a> Session.**call**()

Initialize a call by starting the PhoneRTC handshaking process.

Note that this should be called on the client with `config.isInitiator = false` _before_ the client with `config.isInitiator = true`.

<a name="renegotiate" href="#renegotiate">#</a> Session.**renegotiate**()

Remove and add the Media Stream. This method is useful when updating the session streams. For example:

    // Mute
    session.streams.audio = false;
    session.renegotiate();

Note: This method is not supported in the browser platform.

<a name="close" href="#close">#</a> Session.**close**()

Close the session. The `disconnect` event will be called.