A few notes on what this tool is for.
I created to help me processes a few hundred giga-bites of photos, which had been stored locally and on google photos.
Once I had retrieved the files from google photos via takeout I had approx 200GB of files (plus another 100GB stored locally)
It turned out there were lots of duplicates.

My objectives were to
1) identify and discard the (exact)duplicates
2) keep the one with the best (most accurate) set of tags - this included the most accurate date (google stored everything by date - but not always the right one)
3) catalog all photos to store name, hash, date other tags (occasion, faces)
4) make everything easily searchable
5) experiment with the LMAX ringbuffer as a means of crunching through the data faster than a standard multi-threaded from blocking queue

