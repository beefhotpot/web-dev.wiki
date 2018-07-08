## Forms and Inputs
1. Jumbotron (class) ---- highlighting 
  *  container
2. Form Control
  *  form-group _(div)_
  *  form-control _(input)_
  *  form-inline _(form)_
## Nav Bars
  *  Components of navbar : 
        1. Don't forget the nav tag
        2. header : navbar-header navbar-brand
        3. left side of a navbar: nav navbar-nav  _use li to contain anchor tag_
        4. right sside of a navbar: nav navbar-nav navbar-right
  * Dropdown and collapse function need to include bootstrap javascript CDN and Jquery CDN
  * Make navbar labels collapsed in mobile version : wrap in div class called : collapse navbar-collapse _set an id for the group_
  * Set up collapsed labels button : data-target = "#id"

```

       <nav class="navbar navbar-default">
		<div class="container">
			<div class="navbar-header">
		               <button type="button" class="navbar-toggle collapsed" data-toggle="collapse" data-target="#hamburger" aria-expanded="false">
		                <span class="sr-only">Toggle navigation</span>
		                <span class="icon-bar"></span>
		                <span class="icon-bar"></span>
		                <span class="icon-bar"></span>
		     	        </button>
				<a href="#" class="navbar-brand">BabaAli</a>	
			</div>

			<div class="collapse navbar-collapse" id="hamburger">
				<ul class="nav navbar-nav">
					<li><a href="$">About</a></li>
					<li><a href="#">Contact</a></li>
				</ul>
				<ul class="nav navbar-nav navbar-right">
					<li><a href="#">Sign Up</a></li>
					<li><a href="#">Login</a></li>
				</ul>
			</div>

		</div>
	</nav>

```
## The Grid System
1. Any container has 12 columns

```

   <div class="container">
	<div class="row">
		<div class="col-lg-2 ">COL LG 2</div>
		<div class="col-lg-8 ">COL LG 8</div>
		<div class="col-lg-2 ">COL LG 2</div>
	</div>
  </div>

```
2. Two main features
* four sizes : 
  * large (lg)
  * Medium (md)
  * Small (sm tablet)
  * Xtra Small (xs mobile <768px)
  **_Note: large layout setting is default as md setting. Normarlly we only care about md,sm_**

```

		<div class="col-md-3 col-sm-6 pink">Holiday!</div>

```
* Nested grid system:
  * AKA. Add columns to one columns
  * **_Remember to include in a new row when adding new columns to target column_**
```

		<div class="col-md-3 col-sm-6 pink">
			<div class="row">
				<div class="col-md-6 pink">First</div>
				<div class="col-md-6 pink">Second</div>
			</div>
		</div>

```

## Small Project: Bootstrap image Gallery
1. Unsplash has countless awesome hi-resolution pictures
2. Navbar-inverse make the navbar black
3. include hi-resolution pictures within a div class of thumbnail can make it fit in the grid column
4. Bootstrap has free glyphicons available, can add them in front of header and brand (in span)
5. class navbar-fixed-top makes navbar always on the top of the webpage
6. Setting paddings to the body can avoid nav bar covering the content, normally it should be set to 70px
7. Fontawesome is more popular for choosing glyphicons
8. A good trick to specification : use chrome inspect function to see what class is really functioning, then alter it
