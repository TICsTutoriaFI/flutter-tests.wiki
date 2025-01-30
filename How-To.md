## Start receiving answers

### Starting the backend

Download PocketBase from their official [documentation](https://pocketbase.io/docs/), then run it using:

```bash
pocketbase serve
```

Then go to the dashboard that is in `http://127.0.0.1:8090/_/` and create a new admin account as request by the dashboard.

After successfully creating an admin account go to `http://127.0.0.1:8090/_/#/settings/import-collections` where you can import the schema required by this app. The schema can be downloaded from the [releases page](https://github.com/TICsTutoriaFI/flutter-tests/releases/latest) in the GitHub repository.

Import the schema and wait until the process finishes.

Make sure the API is accessible from outside traffic (you can try using any API to verify this)

### Login in

This tool does not provides a native way to register new users, if you want to register a new user you must use the dashboard or implement your own command.

After creating a new user in the dashboard, tell the candidate to use:

```bash
dart run exam login <user> <password> <server>
```

This command will log the user and preserve a token between sessions so it can send new answers.

## Changing backend
By default this tool expects a [PocketBase](https://pocketbase.io) backend, as this will simplify the making of a backend, if you wish to use other backend solution modify the code inside the `bin/exam.dart`.

The only commands using PocketBase code are `Login` and `Send`