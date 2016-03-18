## How to use response_type "code" (preferred)

NOTE: This is just a writeup of the very simple "can authenticate with grant_type authorization" test in [spec/requests/oauth/oauth_spec.rb](https://github.com/cubing/worldcubeassociation.org/blob/194bf02f53b259074077f81bbdf382416e439453/WcaOnRails/spec/requests/oauth/oauth_spec.rb#L42). Included throughout are links to the relevant parts of the test.

1. First, you need to create an OAuth application [here](https://www.worldcubeassociation.org/oauth/applications/new)

2. Then, click the Authorize button for that new application:

![Authorize button](http://i.imgur.com/p6r5peC.png)

3. That should should take you to a url like `https://www.worldcubeassociation.org/oauth/authorize?client_id=...&redirect_uri=...&response_type=code&scope=>`, where you can approve the appliction:

![Authorize popup](http://i.imgur.com/DskjdYp.png)

4. After you click the green button, you'll be redirected to your redirect url. If you're not running a server yet, you'll be able to just copy that url to extract your "authorization code":

![Success redirect URL](http://i.imgur.com/W5LBBBr.png)

## How to use response_type "token"