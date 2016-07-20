Republish all tags and overwrite with --force:

`php artisan vendor:publish --tag=views --tag=public --tag=lang --tag=migrations --force  --provider="ProVision\Administration\Providers\AdministrationServiceProvider"`

available tags:

`--tag=views` - resouces/views

`--tag=public` - all assets (css, js, images)

`--tag=lang` - resources/lang

`--tag=migrations` - database/migrations
