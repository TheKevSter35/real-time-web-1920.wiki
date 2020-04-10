# Real-time-web Socket.io Chat

<img width="384" alt="fbcf5e3c744fc8350ba8c829eff6c90a" src="https://user-images.githubusercontent.com/43183768/78974178-b46e2800-7b11-11ea-8fc1-e07d580ec645.png">


## Introduction

Real time application where you can communicate with other browsers This application is created with `socket.io` 


## Features

### Create rooms

This chat you can create a room so can other users join. 

```javascript

socket.on('room-created', room => {
    const roomElement = document.createElement('li')
    roomElement.innerText = room
    const roomLink = document.createElement('a')
    roomLink.href = `/${room}`
    roomLink.innerText = join
    roomContainer.append(roomElement)
    roomContainer.append(roomlink)
})
```

<img width="346" alt="7e0a91232390fd27d750c5e8311862a4" src="https://user-images.githubusercontent.com/43183768/78975575-a5d54000-7b14-11ea-9288-b5710c4feda8.png">

Later in this project i wanna connect it with a game api. So if you create a room you can select game and other users that are also play that can or need help with that game can join the room

### Commands
There are a few commands that the user can use. For example

```javascript
const message = messageInput.value
    if(message == '/help'){
        appendMessage(`You: ${message}`)
        setTimeout(function(){ appendMessage(`SERVER: function is not working right now :( `) }, 1000);
        messageInput.value = ''
        
         } 

```
### list of commands

* /room: tells the room name
* /help: a list with commands 

More commands will be added later

<img width="349" alt="513374ad851dc3760580ec037bc9d983" src="https://user-images.githubusercontent.com/43183768/78975935-7a9f2080-7b15-11ea-8840-907ba5af25b8.png">




