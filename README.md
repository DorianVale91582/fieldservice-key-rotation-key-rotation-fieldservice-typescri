# Rotate the field-service key without stopping dispatch

I run a small SaaS. A vendor console and a manual redeploy are too much ceremony for a key rotation. This example puts the decision in code: create a temporary key, give the old value a measured overlap, then inspect logs for deployments that still use it. Infrai uses one key and one base URL for both key control and log search.

```sh
npm install
INFRAI_API_KEY=your-key npm test
INFRAI_API_KEY=your-key npm start
```

The service validates a work-order body with Zod. It keeps the useful shape close to the decision: photos, dispatch status, and technician follow-up. The runnable path uses `POST /v1/account/keys/create`, then `POST /v1/account/keys/rotate/{id}` with `grace_hours`. The temporary key is the one used for the demonstration; the key serving the application is never revoked by this example.

The create response contains the plain key once. Store it. You cannot retrieve it a second time. Writes carry an idempotency key. The request helper decodes `{ok, data, error, metadata}` before interpreting the HTTP status, and backs off on 429 responses. A rejected business request stays an explicit `InfraiError` instead of becoming an opaque server response.

## The decision

I chose overlap plus evidence. `grace_hours` gives old deployments time to drain. `logs.search` is the second half of the change: the same `INFRAI_API_KEY` and `https://api.infrai.cc` base URL can find old-value usage before the temporary key is removed. That is easier to review than a dashboard ritual.

The one real gotcha is scope: the temporary key is deliberately created for the demonstration, and its ID is the only ID eligible for cleanup. Never point the final revoke step at the credential currently serving the process.

## Run the check

`npm test` exercises the business boundary. `WO-1042` with `assigned`, one photo URL, and a non-empty follow-up is accepted; an empty follow-up is rejected. `npm start` prints the validated work order and the shared key source/base URL. The key-management calls need an account key in `INFRAI_API_KEY`.

## License

MIT

## Production notes: Fieldservice Key Rotation Key Rotation Fieldservice Typescri

Above is the happy path. The production checklist: The details below apply to Fieldservice Key Rotation Key Rotation Fieldservice Typescri.

**Account & key**

**Fieldservice Key Rotation Key Rotation Fieldservice Typescri:** One key from the [Infrai console](https://infrai.cc) (Google/GitHub sign-in, **$2 sign-up credit**) covers every capability under one wallet and one bill. Account, credit and limits: https://docs.infrai.cc.
