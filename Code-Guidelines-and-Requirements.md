Please note the use of should, vs must. A standard that says "must", must always be followed. A standard that says "should", should always be followed, but there may be some exceptions where it could be broken.

## Why is this important?

Programming style is not about personal taste.

* It is about rigor in expression.
* It is about clearness in presentation.
* It is about adaptability and longevity.
* Clarity is more important than brevity.
* Good rules help us keep the quality of our programs high.


## File and Directory Naming

**All files and directories must use lower-spinal-case**

NO:
* "MyFile.html"
* "myFile.html"

YES:
* "my-file.html"

**All files and directories should include the title**

NO:
* "new-announcement.html"
* "noac.html"

YES:
* "noac-2018-dates-announced.html"

**All posts must start with the date, using the format YYYY-MM-DD**

NO:
* "noac-2018-dates-announced.md"

YES:
* "2016-31-12-noac-2018-dates-announced.md"


## HTML Attributes

**All HTML attributes must use lower-spinal-case**

NO:  
`<i data-UserID="1">`  
`<i data-userId="1">`  
`<i CLASS="foo">`  

YES:  
`<i data-user-id="1">`  
`<i class="foo">`  

**All HTML attribute values should use lower-spinal-case.**

NO:  
`<i class="Foo">`  
`<i class="fooBar">`  
`<i class="FooBar">`  

YES:  
`<i class="foo-bar">`  


## Anchor Tags (links)

**All external links must specify the full URL, including the protocol, an applicable or default subdomain, the domain and the top-level domain**

NO:  
`<a href="scouting.org">`  
`<a href="http://scouting.org">`  

YES:  
`<a href="http://www.scouting.org">`  

**All internal links must use the site.base_url variable**

NO:  
`<a href="nls">`  
`<a href="/programs/nls">`  

YES:  
`<a href="{{ site.base_url }}programs/nls">`  


## Variables

**Variable names must be in lowerCamelCase**

NO:  
`{% assign FooBar = site.data.foo %}`  
`{% assign FOOBAR = site.data.foo %}`  

YES:  
`{% assign fooBar = site.data.foo %}`  

**Collection variables should be singular**

NO:  
`{% assign sections = site.data.sections.1E %}`  

YES:  
`{% assign section = site.data.sections.1E %}`  

**Array variables should be plural.**

NO:  
`{% assign section = site.data.sections %}`  

YES:  
`{% assign sections = site.data.sections %}`  

**Outputting (interpolating) variables should have a space before and after the variable name**

NO:  
`<p>Hi {{foo.bar}}</p>`  
`<p>Hi {{ foo.bar}}</p>`  

YES:  
`<p>Hi {{ foo.bar }}</p>`  


## Indentation

**Nested HTML elements must be indented with two spaces**

NO:  
`<ul class="list-group">  
<li class="list-group-item">  
<strong>Foo</strong>  
</li>  
</ul>`  
`<ul class="list-group">  
\t<li class="list-group-item">  
\t\t<strong>Foo</strong>  
\t</li>  
</ul>`  
Note the use of `\t` to notate a tab character.

YES:  
`<ul class="list-group">  
  <li class="list-group-item">  
    <strong>Foo</strong>  
  </li>  
</ul>`  

