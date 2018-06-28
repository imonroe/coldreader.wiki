## Why are uploads not working?

Chances are, you are using a Windows system with a virtual machine. Windows doesn't like unix-style symlinks, which the Laravel storage system relies on. Restart your virtual machine with administrator privileges on Windows. Issue a `php artisan storage:link` command from the root of your installation. That should do the trick.
