# Inspiration
[Andreas Moreno Creating Cognito User Programatically ](https://www.andmore.dev/blog/create-cognito-user-programatically/)

# Creating a user

When you have CI/CD pipelines that run automated tests against your APIs you might need to dynamically create users in Amazon Cognito to run them. If that is the case you are in the right place. In this post we’ll be going over what you need to do to create a valid user in Cognito to be used by your automation.
Create user in Cognito

The first thing we need to do is to create a user in our Cognito User Pool. Since this is for automation purposes I am creating users using the andmore.dev domain that I own. I want these users scoped to the specific repository that is running the CI/CD pipeline, so I’m generating a unique user with a UUID.

```
#copy
aws cognito-idp admin-create-user --user-pool-id ~~~User Pool Id~~~ \
--username ~~~Username {default:'${crypto.randomUUID()}'}~~~ \
--message-action SUPPRESS
```

In the commands above, I am generating the username with a new uuid. Since I have email forwarding enabled for my domain, each new user will send me an email. To avoid this side effect I have added the `--message-actions` property as `SUPPRESS`, this will disable any messages from being sent.

This is all we need right? I thought this too, but there is more. The user is created with a temporary password and is not usable yet. Since we are doing this for an automated process, we can’t really go through the flow of opening the email, signing in and changing the password. So let’s see what else we need to do.

# Verify User
Cognito offers a command that allows admins to set a users password, bypassing the manual steps mentioned above.

```
#copy
aws cognito-idp admin-set-user-password --user-pool-id ~~~User Pool Id~~~ \
--username ~~~Username~~~  \
--password ~~~Password {default:'${crypto.randomUUID()+"G1%"}'}~~~ --permanent
```

We first need to generate a password, to keep it simple I’m doing it by creating a new uuid and appending a capital letter, a number and a special character to satisfy the password policy set in my user pool. Now we can provide this to the `admin-set-user-password` command and make sure we pass in the `--permanent` flag, since by default it will set the password as temporary leaving us in the same spot as before.

Now the user is all setup to be able to authenticate using any of the flows you have setup for your Cognito User Pool Client.

# Delete User

You probably don’t want to keep all of these users once your pipeline is done. To delete the user you will need to call the `admin-delete-user` command with the generated username.

```
#copy
aws cognito-idp admin-delete-user --user-pool-id ~~~User Pool Id~~~ --username ~~~Username~~~
```