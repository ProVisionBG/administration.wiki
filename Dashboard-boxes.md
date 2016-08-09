# How to use?

In module routes.php (_app\Modules\ < Module > \Http\routes.php_) insert this:

 
    if (\Administration::routeInAdministration()) {
        //administration menu code

        if (\Administration::isDashboard()) {
            //insert box code here
        }
    }
  

# Boxes

All boxes methods:

    $box->setBoxClass('col-md-3'); //set boostrap column class


### Info box

Preview: 

![info box](http://veneliniliev.com/provision-administration/images/infobox.png)

Code:

    $box = new \ProVision\Administration\Dashboard\InfoBox();
    $box->setTitle('Info box');
    $box->setValue('90%');
    $box->setIconBoxBackgroundClass('bg-red');
    $box->setIconClass('fa-american-sign-language-interpreting');
    \Dashboard::add($box);

### Link box

Preview: 

![info box](http://veneliniliev.com/provision-administration/images/linkbox.png)

Code:

    $box = new \ProVision\Administration\Dashboard\LinkBox();
    $box->setTitle('New orders');
    $box->setValue('5');
    $box->setBoxBackgroundClass('bg-aqua');
    $box->setIconClass('fa-shopping-basket');
    $box->setLink(route('provision.administration.index'));
    $box->setLinkText('View new orders');
    \Dashboard::add($box);

### Html box

    $box = new \ProVision\Administration\Dashboard\HtmlBox();
    $box->setHtml('your html code here');
    \Dashboard::add($box);

## Box development

create class where you want and **extends DashboardBox**: 

    class YourBox extends DashboardBox {
    }

Implement **render** method who will return box html code:

    public function render() {
        return '<div class="' . $this->boxClass . '">your box content here</div>';
    }

Add your box in dashboard:

    $box = new classNamespace\YourBox();
    \Dashboard::add($box);
