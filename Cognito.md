```
#copy
aws cognito-idp admin-create-user --user-pool-id ~~~User Pool Id~~~ --username ~~~Username {default:'${crypto.randomUUID()}'}~~~ --message-action SUPPRESS
```

```
#copy
aws cognito-idp admin-set-user-password --user-pool-id ~~~User Pool Id~~~ --username ~~~Username~~~'}  --password ~~~Password {default:'${crypto.randomUUID()+"G1%"'}~~~ --permanent
```