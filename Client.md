#Client

In the program, we create a new controller instance. This is going to make a TCP client, and create a log-in screen in a separate thread.

In the log-in screen, you will type in a username, and click the connect button. This will call the connect method, which will try to connect to localhost and port 5555, and create a streamWriter & streamReader. This is going to send the username by using the sendData method, which writes the string, that is entered, and flush at the same time.
A lobby thread is then created and a listening for data in it's own thread. Then it will store the userID, which was received from the server. 

Listen for data is going to constantly be listening to the streamReader, if a string contains the word "Room", it is going to add the string to the lobbys listView. Else is going to show the string in the roomForm textbox.

In the lobby, if the create button is pressed, the createRoom enum will be send to the server. If a room name is highlighted, and the join button is clicked, the joinRoom enum will be send to the server. This will send the highlighted rooms index number, send the user ID, and start the room GUI.

In the room GUI, if the send button is pressed, it will send a handledMessage enum to the server. It will then append the string in the messageBox textview.
