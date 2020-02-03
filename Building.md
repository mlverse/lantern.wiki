Automatic builds are triggered on branches using GitHub Actions, manual builds can be triggered as follows:

```
curl -X POST -H "Authorization: token $GITHUB_PAT" -H "Accept: application/vnd.github.ant-man-preview+json" \
-H "Content-Type: application/json" https://api.github.com/repos/mlverse/lantern/deployments --data '{"ref": "master", "required_contexts": [], "environment": "production"}'
```