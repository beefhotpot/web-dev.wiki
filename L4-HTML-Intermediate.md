##	L4 HTML Intermediate
### 1. HTML Table
```
<table border="1">
	<thead>
	<tr>
		<th>Name</th>		<!-- th stands for table head -->
		<th>Age</th>		<!-- 放进thead和tbody为了方便后人认识 -->
	</tr>
	</thead>
	<tbody>
	<tr>
		<td>Rusty</td>
		<td>2</td>
	</tr>
	<tr>
		<td>Red</td>
		<td>Orange</td>
	</tr>
	<tr>
		<td>Yellow</td>
		<td>Green</td>
	</tr>
	</tbody>	
</table>
```
### 2. Form

** Forms need the support of back end**

* ***Input tag*** : create an area to interact with users (container, not the form yet)
     *  more then 30 kinds in "mdn input"
     *  here's an example of login interaction
 ```
 <input type="text" placeholder="username">			
			  <!-- placeholder: default info -->
<input type="password" placeholder="password">
<button>Submit</button>
<!-- or we can use <input type = "Submit"> to create same button -->

 ```
 
 * ***Form tag***
 * Attributes: 
 *     1. ***action*** (where the form be sent)  ***method*** (get request/ send)
     2. by adding *name* attribute, we give data names for better retrieving
 ```
 <form action="http://wikipedia.net" method="GET">
 <input type="text" placeholder="username">			
<input type="password" placeholder="password">
<button>Submit</button>
</form

 ```

### 3.Labels
* add label before each input box as extra captions, also good for **Sight challenging users**
* by using ***for*** and ***id*** attributes combined labels and inputs together
```
	<label for="1">Username:</label>
	<input id="1" type="text" placeholder="username" name="a">
```

### 4.Form Validations(simple)
* 2 types of validation
    1. presence validation : adding "required" attribute --- for text and 
    2. form validation: "required" can do type checking for email

### 5.Dropdowns and Radio Buttons
* radio button --- single choice
    * attributes:                   ***Should be include in a form!!!***
     * ***name*** : can only choose one from the group of same name radio buttons (单选)
     * ***value*** : the value that should be submit
     * type : radio

* checkbox --- multiple choices
* select tag
  ```
  <p> What's your current mood </p>
	<select name="mood">
		<option value="happy">:)</option>
		<option value="neutral">:|</option>
		<option value="sad">:(</option>
	</select>
  
   ```
   * select + option tags
   * attributes: ***name*** and ***value***

### 6.Textarea
* attributes: ***rows*** and ***cols*** and ***name***