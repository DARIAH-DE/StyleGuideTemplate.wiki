# Adjusting an existing application using a templating engine

The [Impactomatrix](https://github.com/DARIAH-DE/Impactomatrix) consists of a number of websites which are generated using a templating engine ([Jinja2](http://jinja.pocoo.org/docs/2.10/)).

Jinja uses a base template, which defines block areas which are to be filled by the specific website information. 
To adjust the app to the new style guide, the main point was to change the base image to the new format. A good starting point was the [example app website](http://dariah-de.github.io/StyleGuideTemplate/front-page-app.html).

The main navigation for the app is to be added to the container `<div class="nav_menu -main">`. 
