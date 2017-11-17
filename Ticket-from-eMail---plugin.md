Our Ticket from eMail plugin is a fork from Combodo's Ticket from eMail (version 3.0.5). 
* **jb-email-synchro** is currently mostly the same as combodo-email-synchro and might be dropped. However, one thing is important here: **use_message_id_as_uid is recommended to be set to 'true' **in a lot of cases to avoid duplicates (Combodo sets it to 'false' by default but this could be undesired for IMAP connections!)


Despite giving our (internal) users very specific guidelines, they kept sending mails with other recipients than just the helpdesk. This couldn't be blocked on Microsoft Exchange. This plugin however is a reworked version of the Combodo extension.

# Basics about policies
There's quite a few policies. 

They all have:
* eMail - behavior: always 'bounce and delete', 'delete', 'mark as error'. Sometimes fallbacks are possible.
* bounce subject - message subject when message is bounced back to sender (caller)
* bounce message - message content when message is bounced back to sender (caller)

In the bounce message, some variables can be used. In fact, most (all?) strings from the EmailMessage class are supported. So in the bounce subject/message, you can use $mail->Subject etc. (list below)

```	
BodyFormat
BodyText
BodyTextPlain (not a property of Email Message, but gives a version with HTML tags stripped)
CallerEmail
CallerName
Date
MessageId 
Recipient
Subject
UIDL
```	

# Configuration
## Mailbox Configuration
* **Mail Server** 	 
* **Login**
* **Password**
* **Protocol** - POP or IMAP
* **Port (993 for IMAP)** - often 993 for IMAP
* **Mailbox (for IMAP)** - the folder, for example InboxTest 	 	 
* **Mail From Address** - errors/bounce messages are sent 'from'
* **Active** - check mailbox 	 	 
* **Debug trace** - debug log 
* **Mail Aliases** - one per line. List each email address (minimum 1)
	 	 
# Behavior on Incoming eMails
* **Behavior** - create only, update only or both 	 
* **After processing the eMail** - delete it right away or keep it on the mail server 	 	 
* **Ticket Class** - which ticket class (see iTop data model, usually UserRequest) 	 
* **Ticket Default Values** - default values for tickets (see iTop data model, example below).
* **Title Pattern** - example: /R-([0-9]{6})/ 	 	 
* **Stimuli to apply** - example: reopen ticket?

```
    service_id:1
    impact:3
    agent_id:395
    team_id:2
    status:assigned
```	 	 

	 	 
# Emails in Error
* **Behavior** - Delete or keep the message in the mailbox 	 	 
* **Forward eMails (in error) To Address**

# Policy: Mail Size
* **eMail** Bounce to sender and delete 	 	 
* **Bounce subject**	 	 
* **Bounce message**
* **Max size (MB)** - 10 	
 	 
# Policy: Forbidden attachments
* **eMail** Bounce to sender and delete 	 	 
* **Bounce subject**	 	 
* **Bounce message**
* **MIME Types** - one per line. Example: application/exe
	 	 
# Policy: No subject
* **eMail** Bounce to sender and delete 	 	 
* **Bounce subject**	 	 
* **Bounce message**
* **Default subject** - example: (no subject)
	 	 
 	 
# Policy: Closed tickets
* **eMail** Bounce to sender and delete 	 	 
* **Bounce subject**	 	 
* **Bounce message**
 
# Policy: Resolved tickets
* **eMail** Bounce to sender and delete 	 	 
* **Bounce subject**	 	 
* **Bounce message**
	 	 
# Policy: Unknown tickets
* **eMail** Bounce to sender and delete 	 	 
* **Bounce subject**	 	 
* **Bounce message**
 
# Policy: Unknown caller
* **eMail** Bounce to sender and delete 	 	 
* **Bounce subject**	 	 
* **Bounce message**
* **Default values for new contact** - see example

```
	org_id:1  
	first_name:Unknown  
	name:Caller 
```

( creates a contact named 'Unknown Caller', belonging to first organization in iTop)
	 	 
# Policy: Other recipients
* **eMail** Bounce to sender and delete 	 	 
* **Bounce subject**	 	 
* **Bounce message**
	 	 
# Policy: Undesired patterns
* **eMail** Bounce to sender and delete 	 	 
* **Bounce subject**	 	 
* **Bounce message**
* **Undesired patterns in subject** - (regex, one per line)

