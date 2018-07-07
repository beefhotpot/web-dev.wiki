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

  '''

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

'''
