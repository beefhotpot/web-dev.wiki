##L3 Introduction to HTML

### 1. HTML basics
> * History: Texts content with instructions on structure - > allow electronic linking
> * General Rule:
>     
>     <tagName> Some content </tagName>
> * Mozilla Developer Network (mdn) - stackflow for web dev

### 2. HTML Boilerplate
```
<!DOCTYPE html>	<!-- HTML5 newest version of html -->
<html>
<head>
		<!-- This is a comment. In sublime, hotkey is ctrl + / -->
		<!-- title is your name in browser's navigation blank -->
	<title></title>
</head>
<body>

</body>
</html>
```

### 3.Basic Tags
> * h1 ~ h6 : h1 from most important heading to less important ones
>      * block level element : each one gets its own line
> * p : paragraph : block level element ( force a new line)
> * strong : bold but different with bold
>    * in-line element
> * em : emphasis (斜体)
>     * in-line element

#### 4. HTML Lists
> * order list :  (sublime里打tagname press tab自动生成tag)
```
	<h4>My List</h4>
	
	<ol>
		<li>Red</li>
		<li>Orange</li>
		<li>Yellow
			<ul>
				<li>Sunflower</li>
				<li>Banana</li>
				<ol>
					<li>Frozen Banana</li>
					<li>Non-Frozen Banana</li>
				</ol>
			</ul>
		</li>
	</ol>

	<ul>
		<li><Strong>Red</Strong></li>
		<li>Orange</li>
		<li>Yellow</li>
	</ul>
```

### 5. div and spans
> * div --- ***block level element***
>     * generic container (group information together)
>     * grouped in div - > share same style
> * span -- ***in-line element, same as div***
>

### 6.HTML Attributes
>* ```<tag name = "value"> </tag>```  ----> pass information in
>* src
>    * ```<img src="corgi.png">```   < no need for /img >
> * a tag
>     * **in-line element**
>     * ```<a href="http://www.google.com">Google</a>```
>     * ``` <a href="page2.html">Go to page 2</a> ``` 
>     * ** Eg1 uses http protocol, Eg2 uses file system(same local file location)**