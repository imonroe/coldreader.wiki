Custom aspect types are easy and quick to develop.

The best way to make your own custom aspect types is to build them within a standard composer-friendly PHP package.

Included with Coldreader is a custom Artisan command to get you started quickly.

From the command-line, simply run:
```bash
$ php artisan coldreader:new aspect_type
```
That command will prompt you for all the information needed to get a running start.
Once you've run through that command, you will find that it creates a new directory for you on the following path:
```
<coldreader root>/packages/<vendor>/<package>
```
By default, the Artisan command sets everything up for building a new aspect type, however, you can also use it to generate the boilerplate you'll want for developing Search Providers as well. (Coming soon.)