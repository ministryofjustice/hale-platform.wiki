The Hale Platform when deployed to Cloud Platform makes use of AWS CloudFront as a Content Delivery Network. This sits in front of our S3 bucket and caches all files within it.
The current policy is set to cache files for 24 hours.
Each environment has its own CDN as shown below.

| DistributionID          | AWS Url      | ARN | Alias    |
| -------------                   | --------- | ---------        | --------- | 
| E1DEVF0W52ANEU                      |   d2k6mqgbdeflqf.cloudfront.net    |   arn:aws:cloudfront::754256621582:distribution/E1DEVF0W52ANEU          |   cdn.dev.websitebuilder.service.justice.gov.uk     | 
|   E1OI0PPQDYJH3A                      |     d347k13hy1ewd0.cloudfront.net     |     arn:aws:cloudfront::754256621582:distribution/E1OI0PPQDYJH3A           |   cdn.staging.websitebuilder.service.justice.gov.uk     | 
|   E1RVIA7ZFSWURS                      |     d3qkiyretfm1yj.cloudfront.net     |     arn:aws:cloudfront::754256621582:distribution/E1RVIA7ZFSWURS            |        | 
|   ES67YMHTVOAOX                       |     d1waln42efcj3o.cloudfront.net     |     arn:aws:cloudfront::754256621582:distribution/ES67YMHTVOAOX            |   cdn.websitebuilder.service.justice.gov.uk     | 