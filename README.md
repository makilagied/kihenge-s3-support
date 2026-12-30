# Kihenge S3 support

Help and problem reports for Kihenge S3, S3-compatible object storage that you
run yourself.

- **Guides:** <https://kihenge-s3-web.vercel.app>
- **A question or a problem:** [search the issues, or open a new one](../../issues).
- **A security problem:** don't open a public issue.
  [Report it privately](../../security/advisories/new).

In an issue, say what you did and what happened, and add the output of these
commands. Issues are public: remove keys, passwords and addresses first.

```bash
docker exec kihenge-s3 kihenge version
docker exec kihenge-s3 kihenge status
docker logs --tail 100 kihenge-s3
```
