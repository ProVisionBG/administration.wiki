# How to use?

In module routes.php (_app\Modules\ < Module > \Http\routes.php_) insert this:

 
    if (\Administration::routeInAdministration()) {
        //administration menu code

        if (\Administration::isDashboard()) {
            //insert box code here
        }
    }
  

# Boxes

### Info box

![info box](http://veneliniliev.com/provision-administration/images/infobox.png)

    $box = new \ProVision\Administration\Dashboard\InfoBox();
    $box->setTitle('Info box');
    $box->setValue('90%');
    $box->setIconBoxBackgroundClass('bg-red');
    $box->setIconClass('fa-american-sign-language-interpreting');
    \Dashboard::add($box);