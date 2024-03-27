# Private Packagist

If you look at the [composer file](https://github.com/ministryofjustice/hale-platform/blob/main/composer.json) you will all in house custom theme and plugins are pulled into the docker image by composer from private packagist

## Adding a new github repo to private packgist

Make sure your new github repo has a composer.json defining the package

Login to private packagist. 

Click 'Add Package' button. Select by URL.

Add the github repo url to the Repository URL field

Then click the create button

You then need to go into the Hale Platform subrepo and add this package

While in the subrepo click add package then Organization Packages

Select the package and press the 'Add selected packages' button




