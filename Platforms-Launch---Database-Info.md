Some changes to the structure and content of the production Hasura instance are required to launch the new platforms version of the publishing stack. These can be accomplished through Hasura migrations, followed by metadata updates, as described below. Info on rolling back these changes in the event of a problem also follows.

## Migrations

```
hasura migrate apply --version 1644590978945 --endpoint https://tinynews-stack.hasura.app/ --admin-secret <SECRET>
hasura migrate apply --version 1644590996949 --endpoint https://tinynews-stack.hasura.app/ --admin-secret <SECRET>
hasura migrate apply --version 1645036768577 --endpoint https://tinynews-stack.hasura.app/ --admin-secret <SECRET>
```

## Rollback

```
hasura migrate apply --version 1645036768577 --endpoint https://tinynews-stack.hasura.app/ --admin-secret <SECRET> --down 1
hasura migrate apply --version 1644590996949 --endpoint https://tinynews-stack.hasura.app/ --admin-secret <SECRET> --down 1
hasura migrate apply --version 1644590978945 --endpoint https://tinynews-stack.hasura.app/ --admin-secret <SECRET> --down 1
```

Rolling back the data will happen as a result of these down migrations, which will remove the `settings` table and the `customDomain` and `subdomain` columns from the `organizations` table.

## Metadata

Once the metadata has been exported from the staging instance, run this command:

```
hasura metadata apply --endpoint https://tinynews-stack.hasura.app/ --admin-secret <SECRET>
```

It should apply without a problem. To double check, run this command to make sure there are no inconsistencies:

```
hasura metadata ic list --endpoint https://tinynews-stack.hasura.app/ --admin-secret <SECRET>
```

## Data

After considering the options for populating the data, I have decided to use a script for the settings table (lots of new rows to insert). I've already written that script, which can be found {add link to script} here.

The other data population task involves supplying the `customDomain` and `subdomain` values for the 6 tiny news orgs in the `organizations` table, which I'd prefer to do by hand. Writing the script seems riskier to me for this one-off, small change.

Once both of these are done, I can review the permissions and ensure all metadata is indeed applied right.
