If you look at the [composer file](https://github.com/ministryofjustice/hale-platform/blob/main/composer.json) you will all in house custom theme and plugins are pulled into the docker image by composer from private packagist

## Adding a new package to private packgist

### Setup your github repo

Make sure your new github repo has a composer.json defining the package

For example 

```
{
    "name": "ministryofjustice/example-plugin",
    "description": "Example Plugin",
    "type": "wordpress-plugin",
    "require": {}
}
```

The options for type are:

wordpress-plugin - standard wordpress plugin
wordpress-muplugin - required plugin thats mu-plugins folder
wordpress-theme - wordpress theme installed into themes folder

### Add Package to Private Packagist

Login to private packagist. 

Click 'Add Package' button. Select by URL.

Add the github repo url to the Repository URL field

Then click the create button

You then need to go into the Hale Platform subrepo and add this package

While in the subrepo click add package then Organization Packages

Select the package and press the 'Add selected packages' button




