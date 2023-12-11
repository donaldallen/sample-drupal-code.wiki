Third Party Database is the membership database that ABC CLIENT uses for their tens of thousands of members. Because of limitations with the API they provide, we built a middleware layer.

### Important - Only work on test database
* **Test Database**: http://blackboard_test.abcclient.org/api/uwapi/
* **Production Database**: http://blackboard.abcclient.org/api/uwapi/

The endpoint in the Postman should only reference the test database, which is `http://blackboard_test.abcclient.org/api/uwapi/`. You can totally make requests to the Production Database, but you should only do that to `GET` data, never to `POST`.

**Note**: You must be connected to the VPN in order for this to work.
