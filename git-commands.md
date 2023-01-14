# Display git version 

### `git version `

### `git --version` 
>  ` git version 2.35.1.windows`

# Stack DEPLOY

`aws cloudformation deploy --stack-name "$BUCKET_STACK" \
    --template-file templates/aws/cloudformation/account-buckets.yaml \
    --parameter-overrides \
        pProjectName=$PROJECT_NAME`