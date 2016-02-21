## First things first
Since you want your nav to work on mobile, you'll have to add this meta tag to the head.
```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```
Also, Slackie doesn't come with any icons (at this point in time). 
You'll probably want to grab a copy of [Font Awesome](https://fortawesome.github.io/Font-Awesome/).

Slackie can only take roughly five nav items right now. Expect an update which lets you add more to come soon. 
### The Desktop Nav
Both the desktop and the mobile nav are wrapped inside of `nav` tags. A basic nav looks like this. 
```html
	<nav role='navigation' class="desktop-slackie">
	<a href="##" class="logo">
		My Webpage
	</a>
	<a href="##" class="slackie-action-btn">
		Action	
	</a>
	<a href="#mobile-nav" class="mobile-nav-trigger icon">
        <i class="your icon fonts bars icon"></i>
    </a>
	<ul>
		<li><a href="##">Home</a></li>
		<li><a href="##">About</a></li>
		<li><a href="##">Contact</a></li>
	</ul>
	</nav> 
```
### The Mobile Nav
The Mobile Nav stands alone and could be placed anywhere in your HTML file. It's automaticly hidden on desktop. 
```html
	<nav role='navigation' id="mobile-nav" class="mobile-slackie">
		<a href="##" class="logo">My Webpage</a>
		<a href="#close" class="close-slackie-mobile"><i class="your icon fonts close icon"></i></a>
		<ul>
		<li><a href="##">Home</a></li>
		<li><a href="##">About</a></li>
		<li><a href="##">Contact</a></li>
		</ul>
		<a href="##" class="slackie-action-btn">
		Action
                </a>
	</nav>  
```
Make sure that the `.close-slackie-mobile` button doesn't actually link to a real element. 
### Hooking it all up 
Slackie requires one thing for it to work properly. The `href` of the `.mobile-nav-trigger` button must link to the `id` of the mobile nav. Keep that in mind when customizing Slackie. That's all, enjoy your pure css responsive navbar!
### Customizing using Sass
You can easily customize Slackie by changing the various properties in the `_variables.scss` file. Head over to the Getting Started page if you need help setting up your SCSS environment. Please enable Autoprefix when compiling for full cross browser support. 