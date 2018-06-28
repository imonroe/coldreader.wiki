## Why are uploads not working?

Chances are, you are using a Windows system with a virtual machine. Windows doesn't like unix-style symlinks, which the Laravel storage system relies on. Restart your virtual machine with administrator privileges on Windows. Issue a `php artisan storage:link` command from the root of your installation. That should do the trick.

## How do I get mail working?

Coldreader relies on the standard mail systems baked in to Laravel.

Check out the excellent documentation from Laravel on configuring mail.

Personally, I have had great results with the Mailgun driver. A Mailgun account is free for the first 10,000 messages a month.