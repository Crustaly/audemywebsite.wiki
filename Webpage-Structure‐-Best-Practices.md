Creating strong website sections and subsections creates a good user experience for ALL users. 

# Best Accessibility Practices for Webpage Structure

## Headers

As shown in this [WebAIM study on screen reader information](https://webaim.org/projects/screenreadersurvey7/#finding), over 60% of respondents try using headers first to navigate through a lengthy website. Less than 8% listened through the entire website as-is to find specific information. As you can imagine, having effective headers grouped with relevant information makes this process much smoother for screen reader users. 

### To make effective and relevant headers think...
* Am I using headers simply for visual effects? 
  * If so, use CSS instead of a header tag
* Does this header make sense without surrounding context? 
  * Can you add more context to the header itself? 
* Is this header directly grouped with the relevant text? 
  * Try surrounding the combined header + text with a single div tag
* Does the heading have the proper level? 
  * There should only be one h1 on a page 
  * While you can skip a header level (ex. a page can have a h1 and two h3 but no h2), heading level should correspond with the real importance of the header 

## ARIA

The most important rule of ARIA: 
**No ARIA is Better Than Bad ARIA!**

If you are going to add ARIA, make sure it is appropriate. 

### But what is ARIA? 

### Learning more about ARIA
* [ARIA Best Practices](https://www.csun.edu/universal-design-center/aria-best-practices)