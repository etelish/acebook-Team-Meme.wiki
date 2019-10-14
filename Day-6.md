Fantastic news: over the weekend, Mark got our Album feature working with local storage. It would appear 'no method' error we had been battling on Friday had arisen as a result of a bug in our albums view: instead of iterating through an array of images, we were simply declaring the album object, which did nothing. 

Pair 1 will take developing Albums further: linking new albums to signed-in users and looking into selecting photos from within an album to delete. 

Pair 2 will work on adding likes and comments to posts, with a view to then applying the same learnings to albums when complete.  



EOD update: 
- Albums can be deleted and edited, and only by their owner. Individual images within an album can also be deleted by their owner. 
- Comments can be added to posts. We've added these as a nested resource, which makes it simple to display the comments relevant to each post in the right place. However, we've run into a problem in submitting the current user's ID when a comment is created. 
