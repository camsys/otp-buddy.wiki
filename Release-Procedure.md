# QA Release Procedure
In the following example, we will assume that we are creating a new release candidate for `v0.3.0`

** Do not create a new release branch, until previous release branch has been tagged as an official release.  E.g. do not create branch 0.4.0 until v0.3.0 has been tagged as a release.**

## Create a Release Branch

1. Make sure that this line `enable_extension "plpgsql"` has been commented out of schema.rb.
1. Update the version number in `application.rb` to be `v0.3.0-rc.1`
1. Commit the changes from steps 1 and 2.
1. Create a release branch called `0.3.0`. Note the missing 'v', this is to distinguish from the tag that will be created as part of the production release, and push it to GitHub.

All bug fixes and changes to the QA release should now happen on the QA branch.  Each time the QA branch is updated, you will need to update the `rc.X` number in `application.rb`.

## Update the QA Server
After creating a release branch, you will need to update the QA server.
On the QA server:
1. Checkout branch `0.3.0` from Github and ensure that you have the latest code on that branch.
1. Run `rake db:migrate` to update your schema
1. Restart the server.

Each time a change is made to the QA branch, you will need to re-run these steps.

# Production Release Procedure
In order to do a production release, you will need to create an official release and then update your production servers.  The following instructions assume that you are creating a new release for version `v0.3.0`

## Create a Release
1. Make sure that this line `enable_extension "plpgsql"` has been commented out of schema.rb.
1. On your release branch, update the version number in application.rb to match the release. Drop the `rc.x`  E.g., `v0.3.0-rc.4` should become `v0.3.0`. 
1. Commit the code and push it to GitHub
1. Create a tag called 'v0.3.0' and push it to GitHub
1. On GitHub, update the tag to be an official release.  For all releases earlier than `v1.0.0`, the release should be marked as a pre-release. Add notes to the release describing the new work. The full list of releases is here: https://github.com/camsys/otp-buddy/releases
1. Merge your release branch back into `master`.

## Update Your Server
1. On your server, checkout the tag called `v0.3.0` from Github.
1. Run `rake db:migrate` to update your schema
1. Restart the server.

## Note on Patches
In an ideal world, no bugs will ever be released. However, in the instance that a bug is found and it is not possible to wait for a full QA cycle to fix the bug, then you will need to release a patch. 

To release a patch, follow the same steps for updating QA and Production, however you will be incrementing the third digit in the version number. E.g., a patch to `v0.3.0` will be released as `v0.3.1`.


