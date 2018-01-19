Welcome to the Indigo-BetterEmail wiki!

This [Indigo](http://www.indigodomo.com/) plugin provides enhances capabilities for sending and receiving email from within Indigo.

Check out the [full documentation](https://github.com/IndigoDomotics/Indigo-BetterEmail/wiki) for a complete description of how to use the plugin. You can always get the latest release directly from the [GitHub repo](https://github.com/FlyingDiver/Indigo-BetterEmail/releases) or from the [Indigo Plugin Store](http://www.indigodomo.com/pluginstore/).

### Installation Instructions

1. Download latest release [here](https://github.com/FlyingDiver/Indigo-BetterEmail/releases).
2. Follow [standard plugin installation process](http://wiki.indigodomo.com/doku.php?id=indigo_7_documentation:getting_started#installing_plugins_configuring_plugin_settings_permanently_removing_plugins).

### Usage

BetterEmail works totally independent of the email system built into Indigo.  It is recommended that you DO NOT use Indigo's email scanning on the same email account you'll be using BetterEmail to scan.  Setting up the same email for sending from Indigo and BetterEmail is OK.

Create BetterEmail devices for each SMTP, IMAP, and POP account you'll be using.  In general, you'll create an SMTP and either an IMAP or a POP device for the email account.  Creating both POP and IMAP devices for the same account is NOT supported.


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

**PluginID**: com.flyingdiver.indigoplugin.betteremail