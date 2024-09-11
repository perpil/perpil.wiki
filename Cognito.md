```
#copy
aws cognito-idp admin-create-user --user-pool-id ~~~User Pool Id~~~ --username ~~~username=Username {default:'${crypto.generateUUID()}'}~~~ --message-action SUPPRESS
```