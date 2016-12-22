To work with server side via socket.io you can use these events:

To listen:
     
      'message' - event to get message, sends message's content as argument
      'new member' - fires when somebody joins chat, sends name as argument
      'remove member' - fires when somebody leaves chat, sends name as argument
     

To emit:
      
      'join' - event to sending new member's name, should sends name as argument
      'message' - event to save new message, should sends message's content as argument
       
