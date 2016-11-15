**User**

A user represents a person on Facebook. The /{user-id} node returns a single user.

    /* make the API call */
    new GraphRequest(
    AccessToken.getCurrentAccessToken(),
    "/{user-id}",
    null,
    HttpMethod.GET,
    new GraphRequest.Callback() {
        public void onCompleted(GraphResponse response) {
            /* handle the result */
        }
     }
    ).executeAsync();

**The fields of a response can be seen here:**
https://developers.facebook.com/docs/graph-api/reference/user/ 



