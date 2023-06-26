# Using GitLab


# STEP 1- Install GITLAB Plugin in Jenkins 

## Install Plugin

**Go to Jenkins > Manage Jenkins > Manage Plugins and install GitLab plugin.**

## Add SSH Credentials

1. Login to your Gitlab Server
1. Create a new GitLab user with access to the repository (this user will be dedicated to only CI/CD related tasks).
1. Create an SSH key pair and link it to the user.
1. Go to Jenkins > Manage Jenkins > Configure System > Git plugin and fill in.
1. Go to Jenkins > Credentials > System > Global credentials > Add Credentials, select kind SSH Username with private key and fill in.

## Add Access Token Credentials

1. Go to GitLab > Settings > Access Tokens.
1. Select all scopes.
1. Generate the personal access token and keep it safe.
1. Go to Jenkins > Credentials > System > Global credentials > Add Credentials, select kind Username and password and fill in.
1. Username will be the GitLab username.
1. Password will be the generated personal access token.


## Configure Plugin

1. Go to Jenkins > Manage Jenkins > Configure System > GitLab, click add and fill in.
1. Select credential created previously.
1. Test connection to see if it has been successfully set up.


## Add Multibranch Pipeline Job in Jenkins

1. Go to Jenkins > New Item.
1. Enter a job name (preferably the name of the Git repository).
1. Select Multibranch Pipeline then click ok.
1. Go to the Branch Sources section, add a Git source and fill in.
1. Select credential created previously.
1. Enter the repository URL.
1. After you save, it will start scanning the Git repository.

## Manually Add Webhook

1. Go to GitLab > REPOSITORY > Settings > Webhooks.
1. Enter the url in the following format: https://JENKINS_URL/project/JOB_NAME.
1. Select push event, and then add webhook.
1. Test the webhook by sending a push event, if you receive a 200 response, then it has successfully been set up.