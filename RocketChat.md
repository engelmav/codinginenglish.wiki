# Installation

When pointed to the DigitalOcean cluster,
```
helm install rocketchat stable/rocketchat --set mongodb.mongodbPassword=<password>,mongodb.mongodbRootPassword=<password>
```

# Enable auth0

In settings, search for `oauth`, and enter the following:
```
Enabled = Yes
URL = https://login.codinginenglish.com/
Token Path = oauth/token
Identity Path = userinfo
Authorize Path = authorize
Token Sent Via = Payload
Login Style = Popup
Scope = openid profile email
```

And in the "My settings" section:
```
Username field = nickname
Name field = name
Avatar field = picture
```