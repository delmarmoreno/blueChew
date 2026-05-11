# BUG-050 - Accessibility Issues
## Type
Accessibility

## Severity
Medium

## Priority 
Medium 

## Environment
Mac OS - Chrome - Version 138.0.7204.184


## Description
According to Lighthouse Report for testing site, the site got a score of 89. 

## Issues
1. Background and foreground colors do not have a sufficient contrast ratio.
2. Touch targets do not have sufficient size or spacing.
3. Heading elements are not in a sequentially-descending order
4. Image elements have [alt] attributes that are redundant text.

## Actual Result 
Testing site has a score of 89 for accessibility on desktop.

## Expected Result
Testing site should have a minimum of 90 for score in accessibility

## Evidence 
blueChew/desktop/accessibility/accessibility_report.pdf