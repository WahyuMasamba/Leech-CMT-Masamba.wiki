# **Deploying Leech-Pro on Heroku with Github Workflows**
## Pre - Requirements
* A GitHub Account
* Heroku Account.
* Some Patience

## Deployment
1. Give a star and Fork this repo.
1. Go to `Repository Settings -> Secrets`
![](https://camo.githubusercontent.com/c07cdcc1717a519b3425ce45cae2c9e5155201de51b4544772f32491933c9fa7/68747470733a2f2f74656c656772612e70682f66696c652f6262386362306563656435636161643638613431622e6a7067)
1. Add the below Required Variables one by one by clicking `New Repository Secret` everytime.
*` HEROKU_EMAIL` Heroku Account Email Id in which the above app will be deployed

* `HEROKU_API_KEY` Your Heroku API key, get it from [https://dashboard.heroku.com/account](https://dashboard.heroku.com/account)

* `HEROKU_APP_NAME` Your Heroku app name, Name Must be unique

* `CONFIG_FILE_URL` Fill [This](https://raw.githubusercontent.com/MaxxRider/Leech-Pro/master/sample_config.env) using any text editor.
![](https://camo.githubusercontent.com/c9c91e8b3acecd1bded3b7d2b0db211ac2ca3e20a37cd33ba762171d93179f21/68747470733a2f2f74656c656772612e70682f66696c652f3138623838323831666564386561373235383433642e6a7067)
![](https://camo.githubusercontent.com/b344139998976b36deceb0efe67e909111d5325c081f5f1dcf76a0d0b5ae3781/68747470733a2f2f74656c656772612e70682f66696c652f6166346334626162643530613565663663366530352e6a7067)
![](https://camo.githubusercontent.com/78da152b1df9612037037050729d2b7ce0376b63bfb65245e8424811425d9a05/68747470733a2f2f74656c656772612e70682f66696c652f3033643163663764313266376239366436396130622e6a7067)

* NOTE: Remove commit id from raw link to be able to change variables without updating the `CONFIG_FILE_URL` in secrets. should be in this form:

``https://gist.githubusercontent.com/username/gist-id/raw/config.env``
***


* You only need to restart your bot after editing config.env gist secret.

1. After adding all the above Required Variables go to Github Actions tab in your repo
1. Select `Manually Deploy to Heroku` workflow as shown below:
![](https://camo.githubusercontent.com/b396b11221633f4fda2ab59a3bd5922de02ad1f1c0cd9d541a4ebb6ba5abb528/68747470733a2f2f74656c656772612e70682f66696c652f3863373133633461663033643232323438643961362e706e67)
1. Then click on Run workflow
![](https://camo.githubusercontent.com/fbffafbc8704496fd2a4448c0265b00844777bed6a96eb3c34dbbe71842295fb/68747470733a2f2f74656c656772612e70682f66696c652f3464653865383366383634303939356263393065332e706e67)
1. Done! your bot will be deployed now.

# NOTE
* Recommended to use 1 App in 1 Heroku account and Don't use bin/fake credits card, because your Heroku account will get banned.
* Don't change/edit variables from Heroku if you want to change/edit do it in config.env from your gist.

# CREDITS
* [Slam Team](https://github.com/SlamDevs) For Giving An Example To Make GitHub Work Flows & Wiki