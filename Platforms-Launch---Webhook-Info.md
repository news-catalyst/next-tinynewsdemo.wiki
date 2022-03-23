The new stack requires a different approach to authorizing API requests to Hasura. This has been accomplished in staging with [a new version of the webhook](https://github.com/news-catalyst/hasura/tree/main/staging-js).

To launch in production, we need to:

1. replace [the production application code](https://github.com/news-catalyst/hasura/blob/main/js/src/app.js) with [the staging version](https://github.com/news-catalyst/hasura/blob/main/staging-js/src/app.js)
2. deploy the production code: `npm run package-deploy --hasuraApiUrl HasuraApiUrl=https://tinynews-stack.hasura.app/v1/graphql --hasuraAdminSecret HasuraAdminSecret=ADMIN_SECRET --airbrakeProjectId AirbrakeProjectId=370876 --airbrakeProjectKey AirbrakeProjectKey=PROJECT_KEY`
3. test the API: `curl -XGET -H 'TNC-Site: next-tinynewsdemo' $API_URL/webhook`