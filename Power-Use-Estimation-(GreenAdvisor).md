# Analysis:

The app's energy consumption have changed significantly. The compared commit for this report is 481fdf9cb2491a0fa6e82b0fc8350efd77de86d5 and 9e8c5ca5e3b769fc83d0cac782e77f1c9f99a1e4. 

The most significant changes are about file and threads. According to system call change data, the new version is "using more threads than the previous version", which is true. Because all pushing online action needs to write information into thread. And data also shows that new version is "accessing fewer number of files than the previous version", which is not true, for they should be using same number of files. But the descriptions which saying new version is "doing more number of I/O operations than the previous version" is true. We allow user to change account by entering their name. 

In other fields, "doing more network related operations using Database/Web than the previous version" is accurate, for we add a website to store user list, allowing different users to save their own data. And we do wrote and read "more often than the previous version", because we rewrite part of our functions and did more tests. 



- [System Call Change Data and recommendation](https://rawgit.com/CMPUT301W15T06/Project/master/power/Report.html)

- [Database](https://github.com/CMPUT301W15T06/Project/blob/master/power/database.db)