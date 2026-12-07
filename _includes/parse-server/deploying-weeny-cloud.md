## Deploying on Weeny Cloud

The [Parse Server template on Weeny Cloud](https://weeny.cloud/deploy/parse-server) runs Parse Server and MongoDB in Docker on a VM you administer, with persistent storage and private HTTPS access.

1. Open the [Parse Server template](https://weeny.cloud/deploy/parse-server) and deploy it to a server.
2. Connect to the VM over SSH and read `/data/parse-server/initial-login` for the application ID and master key.
3. Open `/parse/health` on the deployment's private HTTPS address to check that Parse Server is running. Use the application ID in your SDK and keep the master key on the server.

See the [Parse Server recipe](https://weeny.cloud/recipes/parse-server) for configuration and backups.
