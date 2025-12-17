
```md
# Cleanup runbook

## CloudWatch
- delete alarms: `cf-4xx-*`, `cf-5xx-*`

## CloudFront
1) Disable distribution (set `Enabled=false`), update with correct ETag
2) Wait until `Status=Deployed` AND `Enabled=false`
3) Delete distribution using latest ETag
4) Delete OAC using its ETag

## S3
- remove objects
- delete bucket

## Sanity checks
- `NoSuchDistribution`
- `NoSuchOriginAccessControl`
- `HeadBucket 404`
```
