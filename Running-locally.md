For Eclipse:
1. Install [Google Cloud SDK](https://cloud.google.com/sdk/)
2. Install the Google Cloud Platform & Vaadin eclipse plugins
3. Run "gcloud beta emulators datastore start" in the terminal
4. Set the DATASTORE_EMULATOR_HOST environment variable to localhost:8081
5. /Users/jonatan.jonsson/Applications/google-cloud-sdk/bin/java_dev_appserver.sh ~/code/malmo-improv/target/reservations-simple-1.0-SNAPSHOT/