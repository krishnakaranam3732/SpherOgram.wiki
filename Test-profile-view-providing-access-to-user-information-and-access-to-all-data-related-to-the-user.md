# Test profile view providing access to user information and access to all data related to the user, e.g., summary list of users being followed, summary list of articles/posts/reviews written by the user, etc.

This test is executed through displaying the posts of all the users a user is following, that is a Feed which contains the posts created by the users we are following.

Let Us consider the users alice and dan.

1. Login using alice's credentials : alice/alice.
2. go to search in the header navigation bar.
3. after search page loads, type in dan's username ie, dan
4. click search.
5. details of dan are displayed below with options to follow dan or view his profile/posts page.
6. we can view the profile of dan containing information and posts posted by dan. click on follow button to follow dan.
7. The button changes to unfollow. so Alice is now following dan.
8. if dan posts a post, alice will be able to view the post in her feed. Or if dan posted some posts the the near past, Alice will be able to view those posts in the Feed.

Alice can also follow bob, Charlie and get the posts by these users in feed.