Welcome to the tapin-project wiki!

**Feature List **

**1.Drink CRUD**
Visitors can...
- **Read:** Search for beers, and view the beer's profile.
- Logged in users can...
 **Create:** 
- If a beer can't be found, a user can create a beer(beer name, brewery name, abv, ibu, style, description) 
**Read:** 
User can 
- view beers they've checked in. 
- also view a review feed.
**Update:** 
- view their profile and update their checkins
**Delete:** 
- delete their check-ins

**2.Checkins**
- Visitors can view checked in beers by other users
- Logged in Users can CRUD checkins

**Navigate**
- login page
- home page(shows checkins)
- brewery page
- beers


**4.Review Feed**
- Visitors can view review feed
- Logged in Users can view review feed and toast(like) other checked in beers from other users


**Schema**
**Users**
- id
- email
- password

**beer**
- id
- beer name, 
- brewery name, 
- abv, 
- ibu, 
- style, 
- description
- userId

**Checkin**
- id
- description
- rating
- location
- userId
- beerId

**Toast**
- id
- userId
- beerId









