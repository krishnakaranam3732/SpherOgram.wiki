# test domain object to domain object use case

We have a Post object and an Image object that is being retrieved as a API call.
The relation between these two objects is that the Image is represented by a Unique Pano ID which is stored in the post.

1. Login using alice's credentials : alice/alice.
2. On the header click on "My Posts".
3. The posts are displayed with images that are created by Alice.
4. The Post object is stored on the database and with an API call we are getting the Image ID with a Unique Pano ID.
.
This can be stated as an example of Object to Object domain Use case.