This command deletes GitHub artifacts over a certain size, created before a certain date via the github ClI:

```
gh api repos/geordie/kgcash/actions/artifacts \
  --paginate \
  --jq '.artifacts[]
        | select(.size_in_bytes > 8*1024*1024)
        | select(.created_at < "2025-11-21T21:52:21Z")
        | .id' | xargs -I {} gh api --method DELETE /repos/[OWNER]/[REPO]/actions/artifacts/{} --silent
```
