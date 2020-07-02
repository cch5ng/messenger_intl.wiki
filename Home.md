Welcome to the messenger_intl wiki!

------
## show friend online status

removed code:

```
  // if(socket) {
  //   socket.on('connect', () => {
  //     socket.send({user_email: user.email, action: 'user connected'})
  //   })
  //   socket.on('disconnect', () => {
  //     socket.send({user_email: user.email, action: 'user disconnected'})
  //   })
  //   socket.on('friend connected', (data) => {
  //     console.log('connected data', data)
  //     if (data.email !== user.email) {
  //       addFriendOnline(data.email);
  //       setConnectCount(connectCount + 1);
  //     }
  //   })
  //   socket.on('friend disconnected', (data) => {
  //     if (data.email !== user.email) {
  //       removeFriendOnline(data.email)
  //     }
  //   })
  // }

```

```
  const [friendsDict, setFriendsDict] = useState({});


      let newFriendsDict = {};
      conversations.forEach(convo => {
        if (convo.user_emails.length) {
          convo.user_emails.forEach(email => {
            if (email !== userEmail && !friendsDict[email]) {
              newFriendsDict[email] = {online: false};
            }
          })
          console.log('friendsDict', friendsDict)
          console.log('newFriendsDict', newFriendsDict)
          setFriendsDict({
            ...friendsDict,
            ...newFriendsDict
          });
        }  
      })

      let newFriendsDict = {};
      conversation.user_emails.forEach(email => {
        if (!friendsDict[email]) {
          newFriendsDict[email] = {online: false};
        }
      })
      setFriendsDict({
        ...friendsDict,
        ...newFriendsDict
      });

  const addFriendOnline = (email) => {
    if (friendsDict[email] && !friendsDict[email]['online']) {
      setFriendsDict({
        ...friendsDict,
        [email]: {online: true}
      })
    }
  }

  const removeFriendOnline = (email) => {
    if (friendsDict[email] && friendsDict[email]['online']) {
      setFriendsDict({
        ...friendsDict,
        [email]: {online: false}
      })
    }
  }


```

```
//else if (data.action === 'user connected') {
    //   console.log('data', data)
    //   socket.broadcast.emit('friend connected', data)
    // } else if (data.action === 'user disconnected') {
    //   console.log('data', data)
    //   socket.broadcast.emit('friend disconnected', data)
    // }
```