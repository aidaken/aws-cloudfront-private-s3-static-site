
```md
# Validation evidence

## 1) Origin is private (direct S3 blocked)
Command:
- `curl -I https://<bucket>.s3.<region>.amazonaws.com/index.html`

Expected:
- `403 Forbidden` (AccessDenied)

## 2) CloudFront serves content
Command:
- `curl -I https://<distribution>.cloudfront.net/index.html`

Expected:
- `200 OK`

## 3) Cache behavior works
Command:
- repeat: `curl -I https://<distribution>.cloudfront.net/index.html`

Expected:
- first request: `x-cache: Miss from cloudfront`
- subsequent: `x-cache: Hit from cloudfront`
- `age` header increases

## 4) HTTPS enforced
Command:
- `curl -I http://<distribution>.cloudfront.net/index.html`

Expected:
- `301` redirect to `https://...`

## 5) Update workflow (invalidation)
Steps:
- update file in S3
- create invalidation: `/index.html`

Expected:
- after invalidation completes, CloudFront returns updated object (new ETag / last-modified)
```

