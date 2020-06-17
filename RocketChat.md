# install

when pointed to the DO cluster,
```
helm install rocketchat stable/rocketchat --set mongodb.mongodbPassword=<password>,mongodb.mongodbRootPassword=<password>
```

# enable auth0

In settings, search for `oauth`

Enabled = Yes

URL = https://ACCOUNTNAME.auth0.com/

Token Path = oauth/token

Identity Path = userinfo

Authorize Path = authorize

Token Sent Via = Payload

Login Style = Popup

Scope = openid profile email


My settings:
Username field = nickname
Name field = name
Avatar field = picture