The [CYF fork][1] of this repo includes default configuration for MongoDB. Without further configuration (e.g. updating `server/db.js`), the app will not work correctly without one of the following:

 1. A _local_ database, running on the default port (`27017`). You can either install this using the [official instructions][2], or start it using [Docker][3]:

    ```
    docker pull mongo
    docker run --publish 27017:27017 mongo
    ```

 2. A _remote_ database, configured by setting the `MONGODB_URI` environment variable to an appropriate connection string. For example, if you're using [MongoDB Atlas][4], it will look something like:

    ```
    mongodb+srv://<username>:<password>@<account>.<cluster>.mongodb.net/<database>?retryWrites=true
    ```

  [1]: https://github.com/CodeYourFuture/cyf-final-project-starter-kit
  [2]: https://docs.mongodb.com/manual/administration/install-community/
  [3]: https://www.docker.com/
  [4]: https://www.mongodb.com/cloud/atlas