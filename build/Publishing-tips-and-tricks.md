
<!-- toc start -->
<details open="true">
  <summary><strong>Table of contents</strong></summary><br />

- [Linking to an anchor on the same page:](#linking-to-an-anchor-on-the-same-page:)
- [How to open a destination page in a new window](#how-to-open-a-destination-page-in-a-new-window)
- [How to create em dash with markdown](#how-to-create-em-dash-with-markdown)
- [Applying grid to images and content](#applying-grid-to-images-and-content)
- [Adding a horizontal rule](#adding-a-horizontal-rule)


<br />
</details>
<!-- toc end -->

Here are some tips and tricks for using the Gatsby theme.

### Linking to an anchor on the same page:

Instead of using the full URL string:

`[Related components](https://www.ibm.com/standards/web/carbon-for-ibm-dotcom//patterns/lead-space#related-components-and-patterns)`

simply use the last hash-tag segment:

`[Related components](#related-components-and-patterns)`

### How to open a destination page in a new window

Instead of linking with markdown as follows:

```[link](https://ibm.box.com/s/26ze6is6ff50nohlx5v28fubkh2w2f2x)```

Link using the HTML anchor tag as follows:

```<a href="https://ibm.box.com/s/26ze6is6ff50nohlx5v28fubkh2w2f2x" target="_blank">link</a>```

<hr>

### How to create em dash with markdown

Add the `&mdash;` in between the name and the &mdash; will show up.

<hr>

### Applying grid to images and content
Use the following two React components to create rows and columns.

`<Row>` creates a row.
`<Column>` creates a column.

The following example creates a column structure that spans 8 columns, leaving the right 4 columns empty.

```
<Row>
<Column colMd={8} colLg={8}>

![Base type size change](../../images/guidelines/expressive-theme/exp-theme-research-visual.png)

</Column>
</Row>
```

<hr>

### Adding a horizontal rule

Use the following element:

`<hr/>`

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

**[[ Markdown cheatsheet ]]** (0)

**[[ Markdown utility ]]** (0)

**[[ Masthead L0 ]]** (0)

**[[ Masthead L1 ]]** (0)

**[[ Masthead ]]** (0)

**[[ Mega menu ]]** (0)

**[[ Pictogram item ]]** (0)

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