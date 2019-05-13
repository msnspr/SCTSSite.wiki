Breadcrumb navigation should be used on every page aside from the homepage. The purpose of Breadcrumb navigation is to provide access to any higher level pages throughout the website without the need for a main navigation bar.

An example of this navigation method can be found below:

```html
    <nav> <!--Breadcrumb Navigation-->
        <div class="nav-wrapper green darken-1">
          <div class="container">
            <a href="./index.html" class="breadcrumb">Home</a> <!--Do Not Change-->
            <a href="#!" class="breadcrumb">Second</a><!--Replace href with link to page and text-->
            <a href="#!" class="breadcrumb">Third</a><!--Replace href with link to page and text-->
          </div>
        </div>
      </nav>
```

Every template page should have Breadcrumb navigation built in, but it is essential to update navigation itself in order to ensure that it is accurate to the pages themselves. 

Breadcrumb navigation should be placed directly above the footer.