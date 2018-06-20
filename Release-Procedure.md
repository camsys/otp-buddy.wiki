# QA Release Procedure
In the following example, we will assume that we are creating a new release candidate for `v0.3.0`
## Create a Release Branch

1. Make sure that this line `enable_extension "plpgsql"` has been commented out of schema.rb.
1. Update the version number in `application.rb` to be `v0.3.0-rc.1`
1. Commit the changes from steps 1 and 2.
1. Create a release branch called `0.3.0`. Note the missing 'v', this is to distinguish from the tag that will be created as part of the production release, and push it to GitHub.



## Update the QA Server
After creating a release branch, you will need to update the QA server.
On the QA server:
1. Checkout branch `0.3.0` from Github and ensure that you have the latest code on that branch.
1. Run `rake db:migrate` to update your schmea
1. Restart the server.

Each time a change is made to the QA branch, you will need to re-run these steps.

# Production Release Procedures
## Prerequisites 
Ensure that the line:
```
enable_extension "plpgsql"
```
is not present in db/schema.rb

## Update the Version Number

## Create a New Release 

## Merge the Release Branch back into Master
