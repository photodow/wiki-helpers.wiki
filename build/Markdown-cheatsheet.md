
<!-- toc start -->
<details open="true">
  <summary><strong>Table of contents</strong></summary><br />

- [Heading & paragraph styles](#heading-&-paragraph-styles)
- [Images](#images)
  - [Caption](#caption)
- [Lists](#lists)
- [Tables](#tables)
- [Code & syntax highlighting](#code-&-syntax-highlighting)


<br />
</details>
<!-- toc end -->

This is a page template that you can use to style a new page to the Carbon for IBM.com website.


## Heading & paragraph styles

```
<PageDescription>

This is the styling for the large intro paragraph at the top of the page.

</PageDescription>
```



	## This generates an H2 heading 
	
	### This generates an H3 heading 
	
	#### This generates an H4 heading. 
	
	**This is bold text.**
	
	_This is italic text._ 
	
	This is a normal paragraph with a [link](http://www.link.com).
	
	> This is a block quote.
	


## Images

This generates a basic image at 12 columns:

	![image alt text](images/name.png)



This generates images at different widths. 
<br/> 
Change the `cols=` value to `12` for full width images that span 12 columns or `8` for paragraph width image at 8 columns.

```
<Row>
<Column colLg={8}>

![image alt text](images/name.png)

</Column>
</Row>
```


This generates a fixed image for spec style tab images

```
<div className="image--fixed">

![image alt text](images/name.png)

</div>
```
<!--
Use this syntax for grouped images (2 in a row or 3 in a row):

	**
	![image alt text](images/name.png)
	![image alt text](images/name.png)
	**

	**
	![image alt text](images/name.png)
	![image alt text](images/name.png)
	![image alt text](images/name.png)
	**


Use this syntax for overlay images:

	_
	![image alt text](images/name.png)
	_
-->

### Caption
This generates a caption:

```
<Caption>Insert caption content here.</Caption>
```

This is how to use a caption with an image component:

```
<Row>
<Column colLg={8}>

![image alt text](images/name.png)

<Caption>Insert caption content here.</Caption>

</Column>
</Row>
```

```
<div className="image--fixed">

![image alt text](images/name.png)

</div>

<Caption>Insert caption content here.</Caption>
```

## Lists

	* This is a bulleted list
	* List item 2 

* This is a bulleted list
* List item 2 

## Tables

	| COL 1      | COL 2   |  COL 3     |
	|------------|---------|------------|
	| Row 1A     | Row 1B  | Row 1C     | 
	| Row 2A     | Row 2B  | Row 2C     | 
	| Row 3A     | Row 3B  | Row 3C     | 

You can reference this [table generator](https://www.tablesgenerator.com/markdown_tables) for easy table creation. 

## Code & syntax highlighting

We support inline code and code blocks. 

	Inline `code` has `back-ticks around` it.
	
	
	```
	Blocks of code are fenced by lines with three back-ticks 
	
	``` 

Inline `code` has `back-ticks around` it.

	
```
Blocks of code are fenced by lines with three back-ticks 
	
``` 



---

<!-- backlinks start -->
<details>
  <summary><strong>Back links</strong></summary><br />


**[[ 2020 website content publishing process ]]** (0)

**[[ Accordion ]]** (0)

**[[ Audio player ]]** (0)

**[[ Back to top ]]** (0)

**[[ Button group ]]** (0)

**[[ CTA block ]]** (0)

**[[ CTA section ]]** (0)

**[[ CTA ]]** (0)

**[[ Callout data ]]** (0)

**[[ Callout media ]]** (0)

**[[ Callout quote ]]** (0)

**[[ Callout ]]** (0)

**[[ Carbon for IBM ]]** (0)

**[[ Card group ]]** (0)

**[[ Card in card ]]** (0)

**[[ Card link ]]** (0)

**[[ Card section carousel ]]** (0)

**[[ Card section images ]]** (0)

**[[ Card section simple ]]** (0)

**[[ Card section ]]** (0)

**[[ Card ]]** (0)

**[[ Carousel ]]** (0)

**[[ Content block accordion ]]** (0)

**[[ Content block card static ]]** (0)

**[[ Content block cards ]]** (0)

**[[ Content block headlines ]]** (0)

**[[ Content block horizontal ]]** (0)

**[[ Content block media ]]** (0)

**[[ Content block mixed groups ]]** (0)

**[[ Content block segmented ]]** (0)

**[[ Content block simple ]]** (0)

**[[ Content block ]]** (0)

**[[ Content group banner ]]** (0)

**[[ Content group cards ]]** (0)

**[[ Content group pictograms ]]** (0)

**[[ Content group simple ]]** (0)

**[[ Content group ]]** (0)

**[[ Content item horizontal ]]** (0)

**[[ Content item ]]** (0)

**[[ Content section ]]** (0)

**[[ Cookies ]]** (0)

**[[ Design Office Hours ]]** (0)

**[[ Expressive Theme: research ]]** (0)

**[[ Expressive modal ]]** (0)

**[[ FPO images ]]** (0)

**[[ Feature card block large ]]** (0)

**[[ Feature card block medium ]]** (0)

**[[ Feature card ]]** (0)

**[[ Filter group ]]** (0)

**[[ Filter panel ]]** (0)

**[[ Footer ]]** (0)

**[[ Footnotes ]]** (0)

**[[ General best practices ]]** (0)

**[[ Glossary ]]** (0)

**[[ Horizontal rules ]]** (0)

**[[ Image with caption ]]** (0)

**[[ Image ]]** (0)

**[[ Landscape notification ]]** (0)

**[[ Layout ]]** (0)

**[[ Lead space block ]]** (0)

**[[ Lead space search ]]** (0)

**[[ Lead space ]]** (0)

**[[ Leaving ibm ]]** (0)

**[[ Lightbox media viewer ]]** (0)

**[[ Link list section ]]** (0)

**[[ Link list ]]** (0)

**[[ Link with icon ]]** (0)

**[[ Locale change banner ]]** (0)

**[[ Locale modal ]]** (0)

**[[ Locale ]]** (0)

**[[ Logo grid ]]** (0)

**[[ Markdown utility ]]** (0)

**[[ Masthead L0 ]]** (0)

**[[ Masthead L1 ]]** (0)

**[[ Masthead ]]** (0)

**[[ Mega menu ]]** (0)

**[[ Pictogram item ]]** (0)

**[[ Publishing tips and tricks ]]** (0)

**[[ Quote ]]** (0)

**[[ Same height utility ]]** (0)

**[[ Scroll animations ]]** (0)

**[[ Scroll into view ]]** (0)

**[[ Single select ]]** (0)

**[[ Site feedback ]]** (0)

**[[ Table of contents ]]** (0)

**[[ Tabs extended media ]]** (0)

**[[ Tabs extended ]]** (0)

**[[ Tag group ]]** (0)

**[[ Tag link ]]** (0)

**[[ Translation ]]** (0)

**[[ Type sizes and spacing ]]** (0)

**[[ Video ]]** (0)

**[[ _Sidebar ]]** (0)

**[[ _fs template ]]** (0)


<br />
</details>
<!-- backlinks end -->