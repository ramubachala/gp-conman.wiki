##### Api/login/register: (username, password, first name, last name, email) – success or failure.
##### Api/login/signin: (username, password) – token 
##### Api/login/signout: (token)
##### Api/login/profileupdate: (token, username, firstname, lastname, email)
##### Api/login/password_reset: (email) – redirect to login screen
Schema for APIs:
- 100 users (no real issues. size so small)
- 1000000 users
 - design challenges
 - if we partition based on username (for eg, A's to one partition)
 - if we hash the userid and use the hash to find the partition id (for eg, partition(hash(userid)))
 - does cosmos db support this partitioning algorithm already.
 - Caching - userid/passwordhash in middle-tier
    - write-through cache 
    - redis/memcached (partitioning issues. hopefully redis cluster can handle this)
 - Caching of tokens - 
    - random number generator
    - challenges? how do we ensure its random?
    - precompute random number?
    - challenges? 
        - history
        - lookups - slow??
    - counter 
        - hmac(counter)
        - pre-generate 10000 
        - 2 worker processes - 1 always giving you the one from queue, another one filling the queue. 
        - worker processes go down??
        - red/blue - red is the one active. always generates the odd numbers and does a hmac on that
        - blue can use the even. only becomes active when red is down. so that they dont collide.

1. Users :
   1. username
   2. userid
   3. passwordhash
   4. firstname
   5. lastname
   6. email
   7. user_since
   8. updated_date
   9. last_login
   10. token
   11. islocked
   12. locked_until
   13. followers 
   14. following (quicker)

# Favs API

## Api/follow/Add: (userid, otheruserid)
### future item: block a user
## Api/follow/lookup: ("firstname lastname") – return all followers
## Api/follow/unfollow: (userid, otheruserid)
## Api/follow/list: (current user id) – gets a list of fav ids back

# My Followers/My favorites (decided against having a separate table):
. userid
. type_fav (0-follower, 1-favorite, 2-both)
. otheruserids (link to another table) 
. date_being_followed (bin it.)


challenges:
. with storing followers in a separate table. (joining is not always easy with nosql)
. cassandra (columnar databases.) -- good homework item.
 


userid | type_fav | otheruserid
ramu   | 2        | rick


# Landing page API

## Landing page:
### Api/landing/timeline: (Most recently uploaded from favorites)
### search for a user (what if we want to support search as you type...tru..) 
 #### use 80/20 rule. 20% users generate 80% of the traffic. 
 #### they identify 20% users. 200 million user data. cost analysis - how much RAM is required.  100 KB - ~20 TB - number of servers - 36 GB of RAM.  
### Api/landing/way to consume files that were uploaded by favorites: (alerts showing the file details)
### Api/Notifications: (live websocket, event processor on the server, look up favorites for user and send notifications to all live websockets.)

'''
displaying all the most recently shared media/activity from the favorites
'''