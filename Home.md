Welcome to the Indigo-BetterEmail wiki!


**PluginID**: com.flyingdiver.indigoplugin.betteremail

### Broadcast Messages

    MessageType: messageReceived 
    Returns dictionary:
    {
    	'messageFrom':  	<text string>,
		'messageTo': 		<text string>,
		'messageSubject': 	<text string>,
		'messageText': 		<text string>
	}

    MessageType: messageSent
    Returns dictionary:
    {
    	'messageFrom':  	<text string>,
		'messageTo': 		<text string>,
		'messageSubject': 	<text string>,
		'messageText': 		<text string>
	}
