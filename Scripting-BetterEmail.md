You can send email messages from Python scripts in Actions.  The following subroutine can be called from within your scripts.  Be sure to put in the correct email address and the deviceID for a BetterEmail SMTP device.

    def sendAlertEmail(subject, message):
        bePlugin = indigo.server.getPlugin("com.flyingdiver.indigoplugin.betteremail")
        if bePlugin.isEnabled():
            bePlugin.executeAction("sendEmail", deviceId=12345678, 
                props={'emailTo':'foo@bar.com', 'emailSubject': subject, 'emailMessage': message})
        return

    sendAlertEmail("Test Alert", "This is only a test")