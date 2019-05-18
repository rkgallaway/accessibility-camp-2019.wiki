# Context, Content, Code
 ### Speaker:  Kristin Kinnamon "Technology is only a small part of an accessible website"
* What disabilities impact web use:
  * Visual -can't see images -(sighted people don't read all)
  * Hearing - need captions
  * Motor - inability to use mouse
  * Cognitive - difficulty navigating complex sites
  * https://www.w3.org/WAI/perspectives/keyboard.html
### Context:  who will use your site? what do they want? why? how?
* website visitors are like cats -they do what they want 
  * if not getting needs met, then they go somewhere else
### Content
* must serve your users and the COntext of their use
  * words - not too many, well organized
  * images - that add value
  * video -with captions and transcripts
  * forms -resources, links
* most basic functions / pupose - at bare minimum must be accessible
## Web COntent Accesibility Guidelines(WCAG)
* alt text on images
* captions on videos
* color -not 
* ...
### Accessible content
* content as text -not PDF
* Images - that add meaning
* HEadings- add structure, provide outline
* Avoid Clutter - keep it simple, no fluff or jargon
#### SEO also helps acccesibiility

### Useful info:
* how to make an accessible table (for data not layout) -don't interact as well with assistive technology
* alt tags - empty alt tags `alt=""` 
  * GOOD tells the reader that the image conveys no meaning and it skips it
  * BAD to leave no tag - reader will use title instead
* Link text- make it meaningful - 5 click here -not ideal
  * EXAMPLES
  * more news
## ARIA: Good and Bad
* expands the shortfalls of HTML shortfalls
* language that helps connect js
* keep it simple - don't over-engineer.  too much is clutter
* warn link takes to diff page - warn both sighted and unsighted.  do the same thing
* design question - does a link need to open in a new tab
## Who's responsible for Web Accessibility
* slide  / content from:  Terrill Thompson DO-IT -an accessibility resource
##  access fails:
* low contrast text -remember color-blindedness also maybe
* missing alt texts
* missing form inpts
* ...
## Accessibility testing tools
* real users
* webaim WAVE - paster in a url
* Screen reader simulator - 
* NO COffee vision simulator (for Chrome)
* PDF accessibility checker

### random bits
* bold / strong tags - not so accessible - consider using hidden text - but be careful!  don't overdo
* webaim.org - browsers and tools
* in console. use accessibility tree