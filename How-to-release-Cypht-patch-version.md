# How to release Cypht patch version

Patch version as per MAJOR.MINOR.PATCH is released from 2.x branch following these steps.

1. Fetch 2.x on local `git fetch upstream 2.x`
2. Checkout on 2.x `git checkout 2.x`
3. Create the release branch `git checkout -b release-2.10.1`
4. Cherry pick the required commits starting by the update version to point to the right version `git cherry-pick -x CommitHash`
5. Push the branch to upstream `git push upstream -u release-2.10.1`
6. Create the tag and specify the newly pushed branch
7. Release not is not getting generated automatically, you need to write it manually.
8. Publish the release making it the latest.