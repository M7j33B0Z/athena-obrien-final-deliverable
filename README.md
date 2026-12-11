# Final Deliverable
CSS and HTML for Module 7: Final Deliverable
Package Includes: Published site, Repository, Production website

# Planning evidence: 
My planning package is uploaded in a separate file. It contains The content architecture, sitemap, and a planning package document with the responsive wireframe link and acceptance criteria.

# Build evidence:
## CSS Architecture Evidence (Module 2: CSS Architecture Package) 
### Refactoring evidence
I reduced duplication by creating a single rule for all of the cards on my resume page and all of the figures on my work page. I replaced repeated values such as color font-family, and spacing sizes with variables. 

I clarified naming by giving my color variables names that represent what parts of the website I am styling with them. For example, my green color is mostly used for cards and the nav buttons as well as the hero background, so I named it --hero-card-nav. Before my refactoring, I had four separate card names for each card on my resume page. After refactoring, I named all four cards ".card" instead. This allowed me to write one ruleset for all four cards, instead of one individual ruleset.

### Architecture notes
I chose to use the most common layer order strategy: base, layout, components, utilities, overrides, and print. I chose this order because it goes from broad to more specific, and also follows a simple organizational pattern. I chose tokens that are likely to be reused again and again throughout the design process, such as one consistent border-radius, and all of my colors. I also created some tokens for my fonts so that I do not have to remember the specific sizes intended for each layer of text. 

My naming approach was based in what currently makes sense for me. I named everything what it is. For example, the figures on the work page, are housed in a class called work-grid, and the cards on the resume page are housed in a class called card-grid. I may need to generate more specific names if I add more elements to my pages. I named my colors after what components they primarily style. I used my browser checks to make sure that each CSS rule applied correctly. 

I viewed my website in Firefox and Chrome at 450px, 750px, and 1080px. I also used validation tools to make sure that there were no syntax or semantic issues. In addition, I checked my focus order both manually and in Silktide, to make sure that the buttons tabbed correctly. My manual check was to make sure that the outlines appeared around the buttons, as I had created a command for, and my Silktide check was to make sure that the computer was reading the focus order correctly. 

In both browsers, I used "ctrl + p" to generate a print preview of each page.

On my index page, my print preview had a white background and black text. The nav was hidden, along with the header and footer, and the only colored item on this page was my hero image. This is acceptable because it will print in grayscale and because of its small size, it will not use too much ink.

On my work page, my print preview had a white background and black text. The nav was hidden, along with the header and footer, and the backgrounds behind the images had been removed. Each figcaption remained with its designated figure. The images appeared in color.

On my resume page, my print preview had a white background and black text. The nav was hidden, along with the header and footer. Some of my content was broken up by overflowing, but I will repair this with break-inside: avoid.

On my contact page, my print preview had a white background and black text. The nav was hidden, along with the header and footer, and the only colored items on this page were my placeholders, which will become SVGs. This is acceptable because it will print in grayscale and because of its small size, it will not use too much ink.

## Responsive Layout Evidence (Module 3: Responsive Layout Systems Build) 
### Subgrid Justification
I did not include a subgrid. I do not currently have enough content on my pages to justify a subgrid. However, I might add one later when I write out content for my resume page, if I need to reorganize the written content.

### Testing evidence
I tested my website at 200-450px width, 450-750px width, and 750-1080px width, and at various zoom levels (200%-500%). I did not observe any layout shifts or issues, and the site behaved as expected at all breakpoints. I used Silktide and manual tabbing to check my focus order. Silktide verified that the computer was reading the focus order correctly, and manual tabbing showed me that the focus commands were still working. To test my fallback condition, I wrote a fallback condition to replace display grid, and then toggled display: grid off in Firefox. The fallback condition affected the content and prevented the layout from breaking totally. I added a "custom" contrast preference and tested this by switching my settings to prefer high-contrast. My website successfully adjusted, displaying stripped, black and white content that was still legible even without color. 

## Media/Typography Evidence (Module 4: Media and Typography Optimization Build)
### Optimization Notes
1	The layout shift risk has changed to involve all of my responsive images. I think that they should be slightly smaller at their largest, or they risk impacting the website loading speed.						
2	I could also optimize my text. Depending on the amount of content I add to my website instead of the placeholder text, this may cause a layout disruption.
3 I need to address accessibility concerns raised by the text contrast errors being flagged in Silktide, however, this is a low priority issue because it does not impact the actual layout of the website.

### Documentation / Testing Evidence
I tested my website at 250-450px width, 450-750px width, and 750-1080px width, and at various zoom levels in Firefox and Chrome. I chose these content breakpoints because they are small, medium, and large, and screens smaller than 250px width are difficult to read/unlikely to be used in this context. My website enlarged without any layout shift risks at zooms ranging from 200% to 500%.

I used Silktide to check my accessibility, and Lighthouse to assess the website's performance, file size, and image dimensions. 

In Lighthouse, I had a 100% performance score on all of my pages except my work page, which had a performance score of 52. This indicates successful slow network testing. My images were on my index and work pages were creating some layout shift risks, and it was suggested that I could repair this with "fetchpriority." My fonts were also causing layout shift, so I need to apply the font-display property. In addition, my image file sizes were found to be too large. I also assessed my code for errors using WC3 Validation. All of my relevant images contain alt text, except for my SVGs, which are decorative.

I did not include compression, because I need the images to be of highest possible quality, however, I will probably add compression in the future to increase my website's performance.

## Accessibility Evidence (Module 5: Accessibility, Conformance, and Inclusive Quality Build)

### Test Scope
I tested all four of my pages: my home page, my work page, my resume page, and my contact page. I tested my home page because it is the first thing that my users will see, and I want them to be able to understand what this website is about right away. I tested my work page and my resume page because they involve grid displays that present important information. Users need to be able to see and comprehend the images on my work page, and the information on my resume page. I tested my contact page because I wanted to ensure that potential clients and / or employers would be able to reach me. This page features two important links, and I want to make sure that these links display correctly and do not break. The following tests were not completed, because they do not apply to my website: Forms and tables: labels, instructions, errors, required states, captions, headers, scope, and responsive table strategies; captions, transcripts, embed titles, and reduced-motion behavior.

### Semantic Structure
#### Native HTML: Tested using WC3 Validation
##### Findings:
   + Index page: "Section Lacks Heading" warnings for lines 25, 26, and 35.
   + Work Page: None.
   + Resume Page: "Section Lacks Heading" warnings for lines 23 and 24.
   + Contact Page: "Section Lacks Heading" warnings for lines 23, 24, 26, and 36.
   + Spelling errors across all pages due to filler text, which will be replaced.

#### Page Titles: Manually Tested
Checked all four page titles to make sure that they made sense and appeared in tabs across two browsers (Firefox and Chrome), as well as in the DevTools and inspection window.
##### Findings: 
   + Index Page: None. (In final version, title should be changed to title of website.)
   + Work Page: None.
   + Resume Page: None. 
   + Contact Page: None.

#### Landmarks: Tested using Silktide
Used the "landmarks" check to ensure that all page parts had the correct landmarks.
##### Findings:
  + Index Page: None.
  + Work Page: None.
  + Resume Page: None.
  + Contact Page: None.

#### Headings: Manually tested. (WC3 Validation Outline Viewing)
Used the WC3 Validator to view an outline of all pages and confirm that the headings were correct.
##### Findings:
  + Index Page: None.
  + Work Page: None.
  + Resume Page: None.
  + Contact Page: None.
  
#### Links: Manually tested. 
Opened links in two browsers (Chrome and Firefox) to make sure that they opened correctly and without breaking.
##### Findings: 
   + Index Page: None.
   + Work Page: Must add links to images so that they open in a new tab.
   + Resume Page: None.
   + Contact Page: Must Replace Email Link with actual Mailto Link instead of website link.

#### Accessible Names: Tested using WC3 Validator and Silktide
Used WC3 Validator to scan for errors, and ran an Accessibility Check in Silktide to catch labeling issues. I used the screen reading feature to see how the content of the website flowed.
##### Findings:
   + Index Page: Nav lacks accessible text.
   + Work Page: Nav lacks accessible text.
   + Resume Page: Nav lacks accessible text.
   + Contact Page: Nav lacks accessible text.

### Keyboard and Focus
#### Keyboard focus: Manually tested.
Navigated the pages in Firefox and Chrome with tab, shift + tab, and enter.
##### Findings:
  + Index Page: None.
  + Work Page: None.
  + Resume Page: None.
  + Contact Page: None.

#### Focus order: Tested in Silktide.
Used the focus order check in Silktide to ensure the focus order was correct, and accurately reflected by the keyboard focus.
##### Findings:
  + Index Page: None.
  + Work Page: None.
  + Resume Page: None.
  + Contact Page: None.

#### Focus visibility: Manually tested.
Used mouse and keyboard to navigate website, ensuring that all links and buttons reacted in the intended way in both Firefox and Chrome.
##### Findings:
  + Index Page: None.
  + Work Page: None.
  + Resume Page: None.
  + Contact Page: None.

#### Skip links/current page states: Manually tested.
Tested current page states by clicking between pages, and making sure that each page's button changed color when that page was navigated to in both Firefox and Chrome.
##### Findings:
  Current page states are working correctly. No skip links are included in this website.

#### Keyboard traps: Manually tested.
Navigated the pages in Firefox and Chrome with tab, shift + tab, and enter.
##### Findings:
  + Index Page: None.
  + Work Page: None.
  + Resume Page: None.
  + Contact Page: None.

#### Zoom / Reflow and Text Spacing: Manually tested.
Tested all four pages at 250px, 750px, and 1080px breakpoints and up to 200% Zoom. I performed these tests in two different browsers (Firefox and Chrome) and tested all available screen sizes in Silktide,     to get a full picture of how my website functions.
##### Findings:
  + Index Page: None.
  + Work Page: None.
  + Resume Page: None.
  + Contact Page: None.

#### Contrast: Used Silktide Accessibility Checker.
Ran an Accessibility check in Silktide.
##### Findings:
   + All four pages had a contrast error, stemming from my selected green accent color.

### Media, motion, and alternatives 
#### Image purpose: Manually tested.
Reviewed HTML to ensure that all images are either contained in a picture tag, an img tag, svg tag, or a figure tag depending on their function.
##### Findings:
  + Index Page: None.
  + Work Page: None.
  + Resume Page: None.
  + Contact Page: None.
  
#### Alt text: Checked alt text in Silktide
I ran Silktide's alt text check, and then manually reviewed my HTML to make sure that all of my images had alt text.
##### Findings:
 + Index Page: None.
 + Work Page: None.
 + Resume Page: None.
 + Contact Page: None.
  
#### SVG labels: Used the Silktide screen reader feature to see if my SVGs were labelled in any way.
##### Findings:
 + Index Page: N / A.
 + Work Page: N / A.
 + Resume Page: N / A.
 + Contact Page: My SVGs were not labelled (The screen reader skips them). They are decorative images, and do not need alt text.

#### Fallback links: Manually tested.
The only fallback links I have are font fallbacks. I tested my font fallbacks by deliberately changing my font rules so that my "font-family" property could not identify my chosen font and was forced to default to the fallback.
##### Findings:
 + While I was performing this test, I realized that, while my fallbacks are working, there is something wrong with my @font-face property, because my fallback fonts are appearing instead of my chosen fonts      across all four pages. 

### Screen reader or accessibility-tree sampling: 
I performed screen reader sampling on my Work Page, because I want all users to be able to understand and comprehend my work. I used Silktide to listen to the pages captions. I found that the screen reader only reads my first figure's figcaption, and then does not read the rest of the image captions, because they have all the same text. I would prefer the screen reader to read my alt text instead, so that even users with screen readers can have a clear idea of what the image in my figure looks like.

The limits of this sample is that my figcaptions currently contain filler text, so this does not accurately reflect the typical function of the website, and also that Silktide is one screen reader. Another screen reader or screen reading software might read this page differently, or it might encounter unexpected issues.

### Remediation log: 
See .txt file. (uploaded in folder other-documents)

### Conformance summary: 
#### The following fields appear to conform

Native HTML on the Work Page, page titles across all four pages, landmarks, headings, links, keyboard and focus, focus order, focus visibility, skip links, current page states, keyboard traps, zoom/reflow and text spacing, image purpose, alt text, SVG labels, screen reader.

#### The following fields were fixed
Native HTML on the Index Page ("Section Lacks Heading" warnings for lines 25, 26, and 35.); color contrast error across all four pages.

#### The following fields remain limited
Native HTML on the Resume Page ("Section Lacks Heading" warnings for lines 23 and 24.), and the Contact Page ("Section Lacks Heading" warnings for lines 23, 24, 26, and 36.); spelling errors from filler text; accessible text in the nav on all four pages; fallback links.

#### The following fields should be checked again before release
Native HTML (spelling errors across all pages due to filler text, which will be replaced.); Index Page title, which must match website name; image links, when they are added; email link when it is replaced; fallback links (once font display error is addressed); 

## Discoverability Evidence (Module 6: Discoverability and Structured Content Package)
### Canonical, robots, and sitemap notes
Canonical URLs can be applied now, because I have published this page for testing purposes. I will not be using robots at all, because I want my site to be accessible to potential clients and employers, and I do want my content to appear on google. I will not be creating a sitemap, because my site is very small and mostly consists of internal links. In addition, these internal links all connect to each other.

### Structured Data
I applied structured data to the images on my work page, because I want my work to potentially lead users to my site. I did not apply it to any of my other content, because the other three pages on my site are text-based, and do not fit into any of the categories suggested for structured data on Google Search Central.

### Image Discoverability / Validation Evidence
The images on my work page with structured data passed validation checks on Schema.org and the Google Rich Results test. The HTML files containing images were found to be valid with WC3 Validation.

### Ranking-Claim Limits 
The evidence does not show whether the images on my work page will actually appear in Google search results, though they do contain structured data that should theoretically do so. The evidence also does not show that my site would be highly ranked in a general search, since there is no guarantee that metadata leads to a high search ranking.

# Release evidence: 
## Validation
I validated my HTML and CSS Files using WC3 Validation. All four of my files were valid.
## Broken-link checks
I opened all of my external links in both Firefox and Chrome to ensure that they were linked correctly. This included clicking on my images, opening my flipbook, e-mail and contact links, and navigating my website using the nav links. 
### Findings
+ One of my work page image links (the magazine photo) was broken.

## Responsive regression checks
To test my site's responsiveness, I checked it at different widths in Firefox and Chrome. My breakpoints (revised since the planning package) are 400px, 750px, and 1080px. I chose these new breakpoints because they are small, medium, and large, and screens smaller than 400px width are unlikely to be used in this context as the portfolio images become too small to be viewed properly. I tested my site at variety of zoom levels (from 200%-500%).

My website remains fluid and responsive throughout these breakpoints and zoom tests, even after multiple modifications to the CSS.

## Accessibility spot checks
To test my site's accessibility, I performed a series of tests in Silktide, including the broad accessibility check, a contrast check, and a screen reader test. I had the screen reader read each page to me and looked at where Silktide labelled landmarks. I then repeated my manual tests from the Module 5 Deliverable. I checked that all of my images had alt text, that my pages were titled correctly, and used my keyboard to manually navigate the website using tab, shift, and enter. During this process, I observed focus and active states, and checked for keyboard traps. I also manually checked my headings and image purpose, using WC3 Validator to observe my heading outline.

 + While reading my alt text with the screen reader, I realized that some of my alt text on my work page was not specific enough, and that users lacked context for the image links on my work page.
 + I also observed and deferred some accessibility notes from Silktide that were categorized as warnings, as they were outside of the project scope. These were: having a fixed position for the contact button, and ensuring that the nav and my figcaptions could not be visually confused for a heading. I reviewed the contents of these areas and concluded that, because of their position on the page, it is unlikely that this will happen. In addition, my contact button remains in the same place across pages, and in the same relative position across breakpoints. 

## Performance diagnostic
I ran a performance check in Lighthouse. My pages all scored 100%, except for my index page, which scored 99%. No layout shift issues were detected.

### Findings
+ Index Page - One instance of "This image file is larger than it needs to be for its displayed dimensions. Use responsive images to reduce the image download size."
+ Work Page - Multiple instances of "This image file is larger than it needs to be for its displayed dimensions. Use responsive images to reduce the image download size."
+ Resume Page - N/A
+ Contact Page - N/A

## Compatibility notes 
My site does not include any elements that have compatibility issues. It appeared consistent across both browsers that I tested it in.

## Known limitations
+ The remaining limitation of my site is that it cannot be viewed at a width lower than 400px. (Adding more breakpoints was out of scope.)  

# Technical defense: 
I built a portfolio website so that potential employers and clients could view my work and learn about me. The purpose of this site is so that potential employers and clients have access to my work and my resume, and to demonstrate my abilities so that I can get hired. This site fits that audience and task because it contains an about me section on the "home" page, a "work" page that displays examples of my work and describes what tools I used to make them, a "resume" page that allows users to read a brief version of my resume, and a "contact" page that allows users to get in touch with me through professional channels. 

## What I Tested
I tested my website for a variety of issues. In addition to completing the performance diagnostics and accessibility checks in Lighthouse and Silktide respectively, I assessed my website manually, ensuring that it met basic standards such as not having keyboard traps, repeating my tests from module 5. I tested my site at three breakpoints and a range of zoom options. (400px, 750px, and 1080px and 200% - 500% respectively). I validated my HTML and CSS. My HTML and CSS are valid.

### Findings 
+ During my accessibility tests, I found that some of my alt text on my work page could be a little bit more specific.

In addition, I used Schema.org and the Google Rich Results test to verify that my structured data was working properly, and manually reviewed my metadata, comparing it to the example metadata on the Open Graph Protocol website. According to Google Rich Results, my structured data was missing two optional fields (license and acquireLicensePage), which I purposefully left out as all of my images are my own. (Except for the SVGs, but I did not add structured data to them.)

## What I Fixed
+ I changed the alt text on my expressive typography. Instead of just putting, "This is a graphic representation of the word smear/near/prickly/warped" I added a more specific description, incorporating the fact that it was black text on a white background.
+ I added an h2 to my work page, giving users instructions on how to navigate the image links
+ I changed the explicit image dimensions on the images on my index page and my work page to reduce download size. I made them slightly smaller, to match more closely with the responsive sizes, however a retest showed that this did not remediate the error. I am deferring this issue, as I would prefer to keep the current quality of my images and not have to resort to compressing them.
+ I fixed the broken image link on my work page.

## Limitations
+ My website cannot be viewed below 400px width, because adding more breakpoints was out of scope.
+ The fallback I have in place for display:grid does not work as intended. This issue has been deferred for further testing, so this website remains limited for those on devices that do not support display:grid.
+ Lastly, Lighthouse scores are inconsistent when it comes to issues based around image download size. Fully addressing this issue is out of scope, but my website appears to run correctly and is not experiencing visible layout shift as a result of this issue, so it has been deferred.

# AI disclosure: document meaningful AI use, what you accepted/rejected, and how you verified final work.
I used AI on one deliverable during this course,  to "check my work" and ensure that I was meeting assignment requirements. Below are my module-specific disclosures.

## (Module 2: CSS Architecture Package)
I used AI to check for missing states, only after all of my work was complete. It told me that I was missing the component-specific token, that I had weak utilities, and that I needed a more specific print statement than just changing the background color to white. I checked example print statements on the MDN, and then changed my print statement to include more elements, similar to the examples that I found there. I used the MDN to research print statement components, such as break-inside. I also reviewed information about utility states in the lectures and the MDN. I then re-examined my utilities, and created two new utility states that are more specific after considering my website's needs. For the component-specific token, I added a special flex property inside my contact mode class. (Even though I searched up about component-specific tokens on the MDN, I did not understand that they were supposed to go _inside_ the components they were targeting until received instructor feedback.)

## (Module 3: Responsive Layout Systems Build)
I did not use AI to complete this portion of the assignment.

## (Module 4: Media and Typography Optimization Build)
I did not use AI to complete this portion of the assignment.

## (Module 5: Accessibility, Conformance, and Inclusive Quality Build)
I did not use AI to complete this portion of the assignment.

## (Module 6: Discoverability and Structured Content Package)
I did not use AI to complete this portion of the assignment.

## AI DISCLOSURE FOR FINAL DELIVERABLE
I used AI to perform a final troubleshooting check to ensure that I had not missed any outstanding errors, best practices, or assignment components.

No additional errors were found, though some "corrections" appeared. These corrections were out of scope and reached beyond the contents of this course, so I decided not to address them, except for a note that margin-block and margin-inline did not take 0 auto as a value. I checked this in the MDN (https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/margin-block) and noted that 0 auto fails in the MDN sandbox and is not listed as an option for margin-block and other similar properties. So, I switched back to margin: 0 auto in my body instead.

## Release Readiness
This site is ready for release. The HTML and CSS are polished and semantic, the site fulfills its purpose and function, and contains only minimal issues that have little impact on user tasks.