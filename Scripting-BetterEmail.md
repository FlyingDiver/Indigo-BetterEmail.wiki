
`def sendAlertEmail(subject, message):`

	`bePlugin = indigo.server.getPlugin("com.flyingdiver.indigoplugin.betteremail")`
	`if bePlugin.isEnabled():`
		`bePlugin.executeAction("sendEmail", deviceId=1422637605, `
		`props={'emailTo':'joe@flyingdiver.com', 'emailSubject': subject, 'emailMessage': message})`
		
	`return`
