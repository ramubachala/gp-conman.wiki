##Landing page:
####Api/landing/timeline: (Most recently uploaded from favorites)
####search for a user (what if we want to support search as you type...tru..)
####use 80/20 rule. 20% users generate 80% of the traffic.
they identify 20% users. 200 million user data. cost analysis - how much RAM is required. 100 KB - ~20 TB - number of servers - 36 GB of RAM.
####Api/landing/way to consume files that were uploaded by favorites: (alerts showing the file details)
####Api/Notifications: (live websocket, event processor on the server, look up favorites for user and send notifications to all live websockets.)
Backend Event processor:
1. userid updated/uploaded some mediaid
  1. EventProcessor
  2. Who gets impacted with this update. 
  3. It should go thru all the timeline snapshots. Upload them.
  4. Lookup into a hashtable/update the snapshot. Behind the scenes...go update the table.
  5. Go thru a writethrough cache.
1.TimelineSnapshot:
  1. Snapshot - 
       - { json...last 30 items }
       - { boot the oldest one...prepend the recent one }
       - { list. linked list.}
      - { queue. }
       - { sorted list + hash table. }. (Preferred approach.)
       - { doubly linked list }
       - { min priority queue...of size X. } 
  2. UserId - userid.
  
2. Media: 
   1. MediaId
   13. description.
   2. ShortenUrl
   3. FileName
   4. Url
   5. Size
   6. UserId
   7. ExpiresAt
   8. Likes/dislikes
   9. UploadedDate
   10. Type
   11. Reshares
   12. Blocked
   13. [1,2,3,4] - (dynamic column)


 
Homework items:
Mocha/Chai - nodejs testing frameworks.
TDD - write unit tests.
Express - 

[express](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/Introduction)

[mocha-chai](https://semaphoreci.com/community/tutorials/getting-started-with-node-js-and-mocha)






