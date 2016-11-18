# Front-End
For front end implementation, ArtSnob is using

* [BootStrap](http://getbootstrap.com/) w/ Grayscale CSS theme from [here](https://startbootstrap.com/template-overviews/grayscale/).
* [Flask](http://flask.pocoo.org/) was used as our backend web framework.
* AngularJS was used to handle routing, templates and controllers so that the performance of browsing our site is fast and efficient. We wanted a dynamic website that enabled fast and seamless transition between models and tables rather than hardcoding everything (essentially impossible). This is why we chose Angular.
* Using Angular, we built a majority of our tables with [Angular-smart-table](https://lorenzofox3.github.io/smart-table-website/), a tool we found online that perfectly fit our needs. It handles (some of) the sorting, and (some of) the pagination as well. It's built in features allow for an aesthetically pleasing and quick moving browsing experience for the user. 
* We used [this](https://codepen.io/crashy/pen/JoKMgG) code  as a base to build our background carousel on the splash page. 
*[D3] (https://d3js.org) was used to create the visualization of the of SWEet Outdoors.


The front end began as a primarily Django based web framework, but we overhauled the entire platform for Phase II to implement Angular. We set up a system of controllers, services and templates in order to create the website. Each individual detail page is an offshoot of its table page, making performance faster and access back to the tables themselves quick.

# Back-End
 
* [Digital Ocean](https://www.digitalocean.com/)
* [API Blueprint](https://apiblueprint.org/) is the format of the API design document. See the [language specification](https://github.com/apiaryio/api-blueprint/blob/master/API%20Blueprint%20Specification.md).
* [Apiary](https://apiary.io/) serves as the team's API Blueprint editor, syntax checker, and renderer. View the [rendered documentation](http://docs.artsnob2.apiary.io).
* [Flask](http://flask.pocoo.org/)
* [Requests](http://docs.python-requests.org/) is a Python HTTP library. Requests' simple functions for HTTP methods and its JSON parsing capabilities were invaluable in writing a scraper for the Artsy API.
* [SQLAlchemy](http://www.sqlalchemy.org/) is a SQL toolkit for Python. The Declarative API allowed the team to define data models and easily expand on those models while the concept for Artsnob developed. SQLAlchemy provides a simplified interface to the underlying database and does not restrict access to plain SQL.
* [PostgreSQL](https://www.postgresql.org/) serves as the Artsnob database via SQLAlchemy.
* CORS handling for browsers was managed by [Flask_Cors](https://flask-cors.readthedocs.io/en/latest/), a simple to use flask add-on that solved the bugs we were facing.
* [tmux](https://tmux.github.io/) allowed us to run scripts on our droplet via ssh without fear of losing progress due to a severed ssh connection. This [quick reference](https://gist.github.com/afair/3489752) was helpful for learning and recalling tmux commands.