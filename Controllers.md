There are three types of controllers in Atomar.

* View controllers - for controller regular pages
* Api controllers - for controlling an api end point
* Lightbox controllers - for controller a modal dialog

All of these extend the same base `Controller` class.

##View Controller
View Controllers handle all of the page logic and are activated when their route is visited by a user. Every controller contains two primary methods

    function GET($matches=array()) {

    }

    function POST($matches=array()) {

    }

You may of course add any method you want including additional http methods such as `PUT` and `HEAD`. Just make sure any http methods are uppercase to ensure they are called correctly.

###Navigation
There are a few different ways to navigate within a controller.

*   `$this->go($url)` - Navigates to a new page. If you leave $url blank it will just refresh the page.
*   `$this->go_back()` - Navigates to the previous url. If there is no return url in the session this will just reload the current page.
*   `$this->throw404()` - Does exactly what you think it does.


###Rendering
Controllers are rendered by providing a template file and an optional array of options/variables.

    echo $this->render_view($template, $options);

###Templating
Templating is performed using [Twig](http://twig.sensiolabs.org/).

All templates should be stored in the `views` directory at the root of a module directory.

    {% extends "_base.html" %}

    {% block title %}My page title{% endblock %}

    {% block content %}
    // put some html here
    {% endblock %}

###Exception Handling
Exceptions that occur within a controller of any of it's subclasses can be handled by defining an `exception_handler` method in the class instance. This method will be called and passed the exception object.
