# Test searching a third party API and display summary results :

Alice discovers panoramas through Google Street View Image API

1. Login using alice's credentials : alice/alice.
2. On the home page click on the text "Discover the world of Photospheres".
3. There are two forms, One to search a panorama with a place, address or a country, another to create a post with a panorama ID.
4. Enter a place say Dubai.
5. An image is displayed on the right side which is a 360 degree photosphere taken in Dubai.
6. The image displayed is the result of the API call made with a place name.
7. The panorama ID is populated in the other input field which is the panorama ID of the Dubai Picture which is a result of the API Call.
8. Latitude Longitude details are also received from the API call to Google but not displayed. They are saved in the DB for additional purposes.

The first API call is a Metadata requesting call, we get the location and Panorama Ids from this call.
The second API call returns a 640X640 picture of the panorama because google only allows this tiny image parts as part of the free API.

This is the test case : Test searching a third party API and display summary results.
