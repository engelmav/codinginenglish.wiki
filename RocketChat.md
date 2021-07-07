# Intro

We use Rocketchat for chat. https://meta.wikimedia.org/wiki/Research_on_open_source_team_communication_tools

# Installation

WARNING: RocketChat may leave its admin portal open to the outside world before you lock it down. Disable http routing to the `chat` subdomain before continuing.

When pointed to the DigitalOcean cluster,
```
helm install rocketchat stable/rocketchat -f $CIE_REPO/k8s/rocketchat_helm_values.yaml --set mongodb.mongodbPassword=<password>,mongodb.mongodbRootPassword=<password>
```
You may need to wait a few minutes before trying to access this. Refer to the ingress manifest for the external URL of RocketChat.

# Enable auth0

In settings, search for `oauth`.

Click the button "Add custom oauth" on the top right. *** Note: the name you give to this custom OAuth entry will need to be provided in the callbacks list in Auth0, e.g. `https://chat.codinginenglish.com/_oauth/cieauth0` - if you name it `cieauth0` in the custom oauth section, that's what you need to have in the callbacks list in Auth0 -> Applications -> Settings -> Allowed Callback URLs ***

Enter the below fields. Notice the change in the forward slashes at the beginning and end of the URL and URIs.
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

Then get the OAuth ID and Secret from the secret store and add them to the respective fields.

And in the "My settings" section:
```
Username field = nickname
Name field = name
Avatar field = picture
```

# Configuration

1. General -> Site URL: set to ingress subdomain (e.g. https://somechat.codinginenglish...)

2. General -> Document Domain: set to codinginenglish.com (e.g. https://somechat.codinginenglish...)

3. General -> Disable "Restrict access inside any Iframe"
