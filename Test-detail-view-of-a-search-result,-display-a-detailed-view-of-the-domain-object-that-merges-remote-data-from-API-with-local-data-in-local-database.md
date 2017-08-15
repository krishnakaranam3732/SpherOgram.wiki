# Test detail view of a search result:
Alice searches for a User.

1. Login using alice's credentials : alice/alice.
2. go to search in the header navigation bar.
3. after search page loads, type in bob's username ie, bob
4. click search.
5. details of bob are displayed below with options to follow bob or view his profile/posts page.
6. Click view bob's Profile.
7. bob's profile is displayed. Bob's posts are displayed. The imaged corresponding to the posts are displayed too.
8. The images retrieved are a result of Google Street View Image API which have been queried through a Unique Panorama ID, Which is stored in the database. 

This is a use case testing detail view of a search result, display a detailed view of the domain object that merges remote data from API with local data in local database.