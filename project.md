# Welcome to the karanam-saikrishna-webdev Project SphereOgram wiki!

## Project Description (SphereOgram )

### Provide a 300 to 500 word description of your project
The platform is designed to share photospheres between users using the google maps api. It also allows to view the photospheres shared by the friends of a user using WebVR api for VR compatibility. A user adds other users as friends and share a photosphere of his choice with the user. The user can favorite the photosphere or send back a different one. Any user can add several photospheres as favorites and do CRUD operations on favorites.

### Include a problem statement
There is no platform to share 360 degree photos on the web. Facebook recently introduced this feature but there is no VR support for better viewing. I intend to deal with this problem and in addition to developing a website for sharing the photospheres, I also add the VR compatibility for better viewing of the photospheres.

### Include a high level description of your proposed solution
1. Users register or login into the system.
2. User adds other users as friends.
3. User searches a location for photospheres near the location.
4. User adds the photosphere as a favorite.
5. User might share the photosphere with a friend.
6. user might view his favorite photospheres through VR devices like google cardboard etc.
7. user also interacts in VR to go to the next favorite Photosphere.

### Describe at least 3 potential domain objects
1. Location on the map.
2. Photosphere.
3. Favorites of a user.
4. Friends of a user.

### Describe at least 3 potential human users for your domain
1. User
2. Friend of the user.
3. Administrator who controls the users.

### For each human user, list at least 3 goals the user could accomplish using your Website
1. Register and Login
2. Friend or Unfriend a user.
3. Search for photosphere near a location.
4. Add Photosphere to Favorites.
5. Share photospheres with friends.

### For each human user, list at least 2 relations with other users
1. User has friends.
2. User has anonymous user.
3. User has Administrator who can CRUD the user's account.

### For each human user, list at least 2 relations with domain objects
1. User searches for Photosphere Objects near a Location Object.
2. User shares this Photosphere Object with a friend Object.

### For each domain object, list at least 2 relations with other domain objects
1. User is a domain object and it has relation of friend with other user objects.
2. Photosphere is related to a location object.
3. Photosphere is identified by a PhotosphereID object.

### List any partners that you might work with.
I might be able to work with other partner if he/she is interested in the project.

### If you work alone you would need the following users: an admin user, an anonymous user, and two user roles.
1. Administrator
2. User
3. User friend
4. Anonymous user who is not a friend of the user. or
4. Anonymous user who searches for Photospheres.