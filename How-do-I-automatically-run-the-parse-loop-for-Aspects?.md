Every Aspect has a `parse()` function, which allows it to make updates and changes to itself, or other Subjects or Aspects.

To make sure the parse loop runs regularly, you will want to create a cron job on the server.

Make sure you are logged in to the server with an account which has read-write-execute permissions on the Coldreader files.

Create the cron job in the standard way. On Ubuntu:
```bash
$ crontab -e
```
Add the following line to the file:
```bash
* * * * * php /path/to/coldreader/artisan schedule:run >> /dev/null 2>&1
```

That will run the scheduler once per minute, and your parse functions will execute according to their logic.