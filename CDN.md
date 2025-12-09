The Hale Platform when deployed to Cloud Platform makes use of AWS CloudFront as a Content Delivery Network. This sits in front of our S3 bucket and caches all files within it.
The current policy is set to cache files for 24 hours.
Each environment has its own CDN as shown below.

| DistributionID          | AWS Url      | ARN | Alias    |
| -------------                   | --------- | ---------        | --------- | 
| E2STM6RJ46DP44                      |     d38hsj3esy0zud.cloudfront.net     |     arn:aws:cloudfront::754256621582:distribution/E2STM6RJ46DP44          |   cdn.dev.websitebuilder.service.justice.gov.uk     | 
|     EXGOTE48NOM3E                        |       d3tdnz1qdlumr7.cloudfront.net     |     arn:aws:cloudfront::754256621582:distribution/EXGOTE48NOM3E            |   cdn.staging.websitebuilder.service.justice.gov.uk     | 
|   E1X12N6FAKUF4Y                      |     d10po7lqae3zzc.cloudfront.net     |     arn:aws:cloudfront::754256621582:distribution/E1X12N6FAKUF4Y            |        | 
|   ES67YMHTVOAOX                       |     d1waln42efcj3o.cloudfront.net     |     arn:aws:cloudfront::754256621582:distribution/ES67YMHTVOAOX            |   cdn.websitebuilder.service.justice.gov.uk     | 