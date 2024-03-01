# With Getting Creds
## Sign Up
```
#copy.withCreds
aws cognito-idp sign-up --client-id "~~~Client Id~~~" --username "~~~Username~~~" --password "~~~Password {type:'password'}~~~" --user-attributes Name=email,Value="~~~Email~~~"
```

## Confirm Sign Up
```
#copy.withCreds
aws cognito-idp confirm-sign-up --client-id "~~~Client Id~~~" --username "~~~Username~~~" --confirmation-code "~~~Verification Code~~~"
```
# Without Getting Creds
## Sign Up
```
#copy
aws cognito-idp sign-up --client-id "~~~Client Id~~~" --username "~~~Username~~~" --password "~~~Password {type:'password'}~~~" --user-attributes Name=email,Value="~~~Email~~~"
```

## Confirm Sign Up
```
#copy
aws cognito-idp confirm-sign-up --client-id "~~~Client Id~~~" --username "~~~Username~~~" --confirmation-code "~~~Verification Code~~~"
```