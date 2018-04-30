## Getting started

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

## Walkthrough
For the remainder of this tutorial, we're going to pretend we are working on an aspect type called Diary. For the sake of (my) convenience, we'll put it in the ```imonroe``` namespace.  We will use the name ```cr_diary_aspect``` for the name of the package.

In the root directory of your Coldreader installation, run the following:
```bash
$ php artisan coldreader:new cr_diary_aspect
```
You will be prompted for some information:
```bash
What is the vendor name for this package?:
>imonroe

What is the package name for this package?:
>cr_diary_aspect

Give me a short description of the package.:
>A demonstration of how to build a custom Aspect Type for Coldreader

What is your name?
>Ian Monroe

What is your email address?:                                                                                                      > ian@ianmonroe.com

What is your github username?:                                                                                                    > imonroe
```
At that point, the software will generate all the boilerplate you'll need to get started. It will update your composer.json file, and will add a Service Provider to your config/app.php file.
This is a great time to initialize a git repo to track our work.
```
$ cd packages/imonroe/cr_diary_aspect
$ git init
$ git add .
$ git commit -m 'initial commit'
```
Now you're all set. Set up a Github repo and set it as the origin if you like; all the .md files are already there, and sharing is caring.

### Package file structure
Here's how it's going to look when we get started.
```                                                                                                                             ├── CHANGELOG.md                                                                                                                  ├── CODE_OF_CONDUCT.md                                                                                                            ├── composer.json                                                                                                                 ├── CONTRIBUTING.md                                                                                                               ├── ISSUE_TEMPLATE.md                                                                                                             ├── LICENSE.md                                                                                                                    ├── phpunit.xml.dist                                                                                                              ├── PULL_REQUEST_TEMPLATE.md                                                                                                      ├── README.md                                                                                                                     ├── src                                                                                                                           │   ├── CrdiaryaspectAspect.php                                                                                                   │   ├── cr_diary_aspectServiceProvider.php                                                                                        │   └── Http                                                                                                                      │       ├── Controllers                                                                                                           │       │   └── CrdiaryaspectController.php                                                                                       │       └── routes.php                                                                                                            └── tests                                                                                                                             └── CrdiaryaspectTest.php
```


 