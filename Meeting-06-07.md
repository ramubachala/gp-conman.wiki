Media:

(cost analysis) - 

Brainstorming:

1. Hash the file (so we store only one copy)
2. How do you identify duplicates? 
3. How do we store it?
   1. s3 bucket - separate for each user?
   2. s3 bucket - separate folder for each user?
   3. 1 M users - 100 files every month - each file - 1 GB - 100 PB / how many servers.
   4. IF we hash - then this separate wont work.
   5. how to map file to userid ?
   6. map set of mediaid to users? 
4. split the files - 
   1. generate a hash on the chunk
   2. using the first few bytes of the hash
   3. is generating hash a good idea?
      4. performance?
      5. caching helps with multiple users/from locations?
   4. hashing - 
      6. read the file
      7. apply some kind of hashing.
      8. part of the file can be hashed. (first 1024 bytes of each 1MB in a 25 MB file)
   5. Text files -
      6. apply different logic. 
5. Reading media
   1. when do we read data?
      1. 80/20 rule. 80% of the time they download data from the timeline.
      2. we know user might download files shared with him/uploaded time at a particular time.
      3. there are some efficiencies we can put in place to address performance even further. 
6. integrity check is important.
7. if there are multiple files..
   1. temp storage? 
   2. apply hash?
   3. we need to have a server media processor component.
      4. merge, hash and check for integrity. 
      5. temporary storage and give the download link to the user.
8. integrity check - 
   1. bin item for integrity check. how do we ensure correctness??
9. big data?
   1. big data - unstructured data
   2. storing internet - analysis, indexing, searching.

