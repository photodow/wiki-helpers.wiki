
<!-- toc start -->
<details open="true">
  <summary><strong>Table of contents</strong></summary><br />

- [Introduction](#introduction)
- [IBM Customers](#ibm-customers)
  - [Z system persona](#z-system-persona)
  - [Main user journey personas](#main-user-journey-personas)
    - [1. Biz leaders](#1-biz-leaders)
    - [2. Tech leaders](#2-tech-leaders)
    - [3. Developers](#3-developers)
    - [4. Business analyst](#4-business-analyst)
  - [General workforce within the industry](#general-workforce-within-the-industry)
- [Accessibility is not just about color contrast and color blindness. It's also about age, vision, cognitive abilities.](#accessibility-is-not-just-about-color-contrast-and-color-blindness-it's-also-about-age,-vision,-cognitive-abilities)
- [Base type size](#base-type-size)
  - [General web resources](#general-web-resources)
    - [Desktop, 104PPI at 23 inches](#desktop,-104ppi-at-23-inches)
    - [Laptop, 121PPI at 14 inches](#laptop,-121ppi-at-14-inches)
    - [Phone, 167PPI at 14 inches](#phone,-167ppi-at-14-inches)
  - [Component size](#component-size)
    - [Studies](#studies)
  - [Questions](#questions)


<br />
</details>
<!-- toc end -->

# Introduction
This document is to understand and establish requirements for base type size based on our users to inform the type theming design and development.

<br/>

# IBM Customers

### Z system persona
Z systems main customers are system admins, which require years of experience. According to a survey, they start feeling comfortable in their roles after 10 years.

| Role | Age |
|:--|:--|
|Sr. systems programmer/admin| 50+|
|Mid-level systems programmer | 35+|
|Entry-level programmer | 22+|

<br/>

### Main user journey personas

The Journey System team identified the following four main user persona groups, and their age distribution is as follows.

#### 1. Biz leaders
|Role|Avg age|Ref|
|:--|:--|:--|
|CFO| 50.7 |[ref](https://www.spencerstuart.com/research-and-insight/profile-of-the-fortune-500-cfo-today-and-in-the-future)|
|CMO|52|[ref](https://www.forbes.com/sites/avidan/2017/03/26/a-new-survey-reveals-that-cmos-are-facing-the-shortest-lifespan-in-the-c-suite/#45d13ec04d02)|

#### 2. Tech leaders
|Role|Avg age|Ref|
|:--|:--|:--|
|CTO| 44|[ref](https://insights.dice.com/2017/03/13/long-take-become-cto/)|
|CIO|49.5|[ref](https://www.vell.com/cio-succession-basic-demographics)|

#### 3. Developers
|Age|Percentage|Ref|
|:--|:--|:--|
|20-39 | 17.7%|[ref](https://www.freecodecamp.org/news/2-out-of-3-developers-are-self-taught-and-other-insights-from-stack-overflow-s-2016-survey-of-50-8cf0ee5d4c21/)|
|40+| 17.4%| [ref](https://www.freecodecamp.org/news/2-out-of-3-developers-are-self-taught-and-other-insights-from-stack-overflow-s-2016-survey-of-50-8cf0ee5d4c21/)|

#### 4. Business analyst
|Role|Avg age|Ref|
|:--|:--|:--|
|Business analyst|41.3 years|[ref](https://masteringbusinessanalysis.com/wp-content/uploads/2015/05/ba_salary_survey_2010.pdf)|

<br/>

### General workforce within the industry
|Age group|Percentage|
|:--|:--|
|16-20|5%|
|21-36|35%|
|37-52|33%|
|53-71|25%|
|72+|2%|

[Ref](https://www.pewresearch.org/fact-tank/2018/04/11/millennials-largest-generation-us-labor-force/)

<br/>

# Accessibility is not just about color contrast and color blindness. It's also about age, vision, cognitive abilities.

[Dyslexia](https://www.bdadyslexia.org.uk/advice/employers/creating-a-dyslexia-friendly-workplace/dyslexia-friendly-style-guide)
- Need to maintain minimum 16px

[Health.gov](https://health.gov/healthliteracyonline/display/section-3-3/)
- Choose minimum 16px

[design-system.service.gov.uk](https://design-system.service.gov.uk/styles/typography/)
- The default paragraph font size is 19px on large screens and 16px on small screens.

[Designing for ADHD](http://homepage.divms.uiowa.edu/~hourcade/idc2010-myw/mcknight.pdf)
- In terms of size, 12-point (= 16px) is often suggested for use on a screen

<br/>

# Base type size

### General web resources

[The Responsive Website Font Size Guidelines](https://learnui.design/blog/mobile-desktop-website-font-size-guidelines.html)
- When the user taps on input field with label smaller than 14px, it zooms in.

[16 Pixels Font Size: For Body Copy. Anything Less Is A Costly Mistake](https://www.smashingmagazine.com/2011/10/16-pixels-body-copy-anything-less-costly-mistake/)
- At age 40, only half the light gets through to the retina as it did at age 20. For 60-year-olds, it’s just 20%.
- Nearly 9% of Americans are visually impaired, meaning their vision cannot be completely corrected with lenses.

[WCAG AA](https://accessibleweb.com/knowledgebase/perceivable/1-4-distinguishable/01-04-04-resize-text-level-aa/)
- generally agreed upon size is 16px

[Designing for seniors](https://www.fonts.com/content/learning/fyti/situational-typography/designing-for-seniors)

[the best font size for the web](https://www.imarc.com/blog/best-font-size-for-any-device)
#### Desktop, 104PPI at 23 inches
| | Times | | Arial | |
|---|---|---|---|---|
| Min | 14pt | 19px | 12pt | 16px &#x1F539;  |
| Reco | 18pt | 24px | 15pt | 21px |

#### Laptop, 121PPI at 14 inches
| | Times | | Arial | |
|---|---|---|---|---|
| Min | 10pt | 14px | 9pt | 12px |
| Reco | 13pt | 17px | 11pt | 15px |

#### Phone, 167PPI at 14 inches
| | Times | | Arial | |
|---|---|---|---|---|
| Min | 14pt | 19px | 12pt | 16px &#x1F539;  |
| Reco | 18pt | 24px | 15pt | 21px |

<br/>

# Component size
- Are we okay with mixing 16px body and 14px components?

### Studies
- Body + component pairing
- URX
- Checkout
- Search

<br/>

# Questions
- is it more of the website issue?
- general type size theming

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

**[[ Markdown cheatsheet ]]** (0)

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