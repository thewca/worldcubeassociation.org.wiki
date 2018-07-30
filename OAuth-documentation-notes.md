This "documentation" assumes a lot of knowledge. If you have questions about how WCA OAuth works, please contact the WST directly at <software@worldcubeassociation.org>. We'd love help turning this wiki page into a useful document on how to set up WCA OAuth on third party websites. In the mean time, we have the documentation below. You can also see some example code at in [thewca/wca-oauth](https://github.com/thewca/wca-oauth) repository.

Known open source projects using WCA OAuth:

- [fantasy.cubing.net](https://fantasy.cubing.net/) - GitHub: [coder13/fantasycubing](https://github.com/coder13/fantasycubing)
- [birdflu.lar5.com](https://birdflu.lar5.com/) - GitHub: [larspetrus/Birdflu](https://github.com/larspetrus/Birdflu)
- [cubingza.org](https://cubingza.org/) - GitHub: [AlphaSheep/CubingZA-Website](https://github.com/AlphaSheep/CubingZA-Website)
- [live.cubing.net](https://live.cubing.net/) - GitHub: [cubing/ccm](https://github.com/cubing/ccm)
- wc2017 - GitHub: [viroulep/wc2017](https://github.com/viroulep/wc2017)

## Staging OAuth Application 

When populating the staging database (see code [here](https://github.com/thewca/worldcubeassociation.org/blob/master/WcaOnRails/lib/tasks/db.rake)), we create a "Example Application for staging". You can see the details here: https://staging.worldcubeassociation.org/oauth/applications/1. This application is configured in a very special, insecure way: it allows any redirect uri to be specified when you're using it in the OAuth flow. This means anyone can use it for testing/demo purposes, where you don't necessarily want to mess with state on the real production server.

## How to use response_type "code" (preferred method)

NOTE: If you choose to use a scope other than empty string, be sure to include "public" as one of your scopes.

NOTE: This is just a writeup of the very simple "can authenticate with grant_type authorization" test in [spec/requests/oauth/oauth_spec.rb](https://github.com/cubing/worldcubeassociation.org/blob/194bf02f53b259074077f81bbdf382416e439453/WcaOnRails/spec/requests/oauth/oauth_spec.rb#L42). Included throughout are links to the relevant parts of the test.

1) First, create an OAuth application ([see test code](https://github.com/cubing/worldcubeassociation.org/blob/194bf02f53b259074077f81bbdf382416e439453/WcaOnRails/spec/requests/oauth/oauth_spec.rb#L19-L21)) [here](https://www.worldcubeassociation.org/oauth/applications/new).

2) Then, click the Authorize button ([see test code](https://github.com/cubing/worldcubeassociation.org/blob/194bf02f53b259074077f81bbdf382416e439453/WcaOnRails/spec/requests/oauth/oauth_spec.rb#L22-L27)) for that new application:

![Authorize button](http://i.imgur.com/p6r5peC.png)

3) That should should take you to a url like `https://www.worldcubeassociation.org/oauth/authorize?client_id=...&redirect_uri=...&response_type=code&scope=>`, where you can approve the appliction ([see test code](https://github.com/cubing/worldcubeassociation.org/blob/194bf02f53b259074077f81bbdf382416e439453/WcaOnRails/spec/requests/oauth/oauth_spec.rb#L29-L35)):

![Authorize popup](http://i.imgur.com/DskjdYp.png)

4) After you click the green button, you'll be redirected to your redirect url. If you set your redirect url to `urn:ietf:wg:oauth:2.0:oob`, you'll be redirected back to the WCA website, and it will be very easy to see your authorization code ([see test code](https://github.com/thewca/worldcubeassociation.org/blob/194bf02f53b259074077f81bbdf382416e439453/WcaOnRails/spec/requests/oauth/oauth_spec.rb#L37-L38)):

![Success redirect URL](http://i.imgur.com/nGGQON7.png)

5) Next, you must convert the authorization code you got in step 4 into an access token ([see test code](https://github.com/thewca/worldcubeassociation.org/blob/194bf02f53b259074077f81bbdf382416e439453/WcaOnRails/spec/requests/oauth/oauth_spec.rb#L40-L47))

```bash
~ @kaladin> curl -X POST -F grant_type=authorization_code -F client_id=<APPLICATION_ID> -F client_secret=<SECRET> -F code=<CODE> -F redirect_uri=urn:ietf:wg:oauth:2.0:oob https://www.worldcubeassociation.org/oauth/token
{"access_token":"<ACCESS_TOKEN>","token_type":"bearer","expires_in":7200,"scope":"public","created_at":1458343262}~ @kaladin> 
```

NOTE: Surprising as it may seem, you *do* need to include redirect_uri!

6) Lastly, try hitting the `/me` route with your new access token! ([see test code](https://github.com/thewca/worldcubeassociation.org/blob/194bf02f53b259074077f81bbdf382416e439453/WcaOnRails/spec/requests/oauth/oauth_spec.rb#L76))

```bash
~ @kaladin> curl -H "Authorization: Bearer dfd52608e547abb7d44b209a01ec6f3983494dae25be333b05646361a79632b9" https://www.worldcubeassociation.org/api/v0/me
{"me":{"class":"user","url":"/results/p.php?i=2005FLEI01","id":8,"wca_id":"2005FLEI01","name":"Jeremy Fleischman","gender":"m","country_iso2":"US","created_at":"2010-12-29T22:25:01.000Z","updated_at":"2016-03-17T13:10:02.000Z","avatar":{"url":"https://d1qsrrpnlo9sni.cloudfront.net/uploads/user/avatar/2005FLEI01/1441167621.jpg","thumb_url":"https://d1qsrrpnlo9sni.cloudfront.net/uploads/user/avatar/2005FLEI01/1441167621_thumb.jpg","is_default":false}}}~ 
```

## How to use response_type "token" (implicit authorization)

This is much simpler than the response_type "code" flow described above, but should only be used in pure client side javascript applications, where there is no place to hide your application's secret. Until we write this up in more detail, you will have to deduce how it works from our [test](https://github.com/thewca/worldcubeassociation.org/blob/194bf02f53b259074077f81bbdf382416e439453/WcaOnRails/spec/requests/oauth/oauth_spec.rb#L51).