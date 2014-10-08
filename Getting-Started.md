### Setting up a TURN server

To set up a TURN server, create an Amazon EC2 instance with the latest Ubuntu. Open the following ports in the instance security group:

    TCP 443
    TCP 3478-3479
    TCP 32355-65535
    UDP 3478-3479
    UDP 32355-65535

Open SSH and run:

    sudo apt-get install rfc5766-turn-server
    
Next, edit `/etc/turnserver.conf` and change the following options:

    listening-ip=<private EC2 ip address>
    relay-ip=<private EC2 ip address>
    external-ip=<public EC2 ip address>
    min-port=32355 
    max-port=65535
    realm=<your domain>
    
Also uncomment the following options:

    lt-cred-mech
    fingerprint 

Next, open `/etc/turnuserdb.conf` and add a new user at the end of the file. The format is: 

    username:password

To start the TURN server, run the following command:

    sudo /etc/init.d/rfc5766-turn-server start

### Plugin Installation

Install Cordova:

    npm install -g cordova ios-deploy
    
Create a new Cordova project:

    cordova create <name>
    cordova platform add ios android

Add the plugin:

    cordova plugin add https://github.com/alongubkin/phonertc.git
    
### Usage Example 

Note that this should be done on the callee side *before* the caller side.

```javascript
var phonertc = cordova.require('com.dooble.phonertc.PhoneRTC');

phonertc.call({ 
    isInitator: true, // Caller or callee?
    turn: {
        host: 'turn:turn.example.com:3478',
        username: 'user',
        password: 'pass'
    },
    sendMessageCallback: function (data) {
        // PhoneRTC wants to send a message to your target, use
        // your signaling server here to send the message.
        signaling.sendMessage(target, { 
            type: 'webrtc_handshake',
            data: data
        });
    },
    answerCallback: function () {
        alert('Callee answered!');
    },
    disconnectCallback: function () {
        alert('Call disconnected!');
    },
    video: {  // Remove this property if you don't want video chat
    	localVideo: document.getElementById('localVideo'),
        remoteVideo: document.getElementById('remoteVideo')
    }
});

signaling.onMessage = function (message) {
    if (message.type === 'webrtc_handshake') {
        // when a message is received from the signaling server, 
        // notify the PhoneRTC plugin.
        phonertc.receiveMessage(message.data);
    }
};
```