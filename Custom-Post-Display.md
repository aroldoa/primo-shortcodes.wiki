##Shortcode Summary

This shortcode will be used to display a listing of post items on any given page.

***

##Use cases

### 1. Oldest posts
User wishes to simply show posts from the beginning of time.

Example:

`[posts order="ASC" orderby="date"]`

Note:

The orderby attribute is set to "date" by default.

### 2. Latest posts
User wants to display his custom post type of projects in a ladder type grid.

Example:

`[posts gridtype="ladder" cptname="projects"]`

***
##Elements Utilized

* Title
* Featured Image
* Excerpt
* Date
* View Project Link

***

##Attributes
* id
* numcols
* cptname
* gridtype
* type
* orderby
* order
* owlslider


###Attributes Explained
`id`(optional)

Used for adding an identification name to the element which will contain the posts.

_Default: owl-slider-wrapper_

Example:

`[posts id="my-posts"]`
***

`numcols`(optional)

With this attribute, the user can specify the number of columns to be used for displaying his posts.

_Default: 4_

_Note: number of columns is based on the default 12 columns of twitter bootstrap._

Example:

`[posts numcols="3"]`

***

`numposts`(optional)

With this attribute, the user can specify the number of posts per page.

_Default: 4_

Example:

`[posts numposts="20"]`

***

`cptname`(optional)

This attribute retrieves all posts from said Custom Post Type, hence the cpt abbreviation.

_Default: post_

Example:

`[posts cptname="projects"]`