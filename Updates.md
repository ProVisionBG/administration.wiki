# Republish assets

Republish all tags and overwrite with --force:

`php artisan vendor:publish --tag=public --tag=lang --force  --provider="ProVision\Administration\Providers\AdministrationServiceProvider"`

available tags:

`--tag=public` - all assets (css, js, images)

`--tag=lang` - resources/lang

# Automatic publish assets
  add to  `post-update-cmd` in composer.json `"php artisan vendor:publish --tag=public --tag=lang --force --provider=\"ProVision\\Administration\\Providers\\AdministrationServiceProvider\""`  


