# Installation

Begin by installing the package through Composer.

    composer global require "fxp/composer-asset-plugin:@dev"

and 

    composer require provision/administration

Once this operation is complete, simply add the service provider classes to your project's `config/app.php` file:

    ProVision\Administration\Providers\AdministrationServiceProvider::class

And that's it! Start building out some awesome websites!