# BUG-003 - CTA "Select a Plan" appears earlier than reference site

## Type
UI - Layout 

## Severity
Medium 

## Priority 
Medium 

## Environment
Mac OS - Chrome - Version 138.0.7204.184
Mac OS - Safari - Version 16.6.1


## Description
The testing site displays the "Select a Plan" CTA immediately at the product carousel, while the reference site displays the CTA further down when the feature cards are visible. 

## Steps to Reproduce
1. Go to testing site: https://get.bluechew.com/dailytad-product 
2. Scroll down a bit on the product carousel 

## Actual Result 
A CTA "Select a Plan" is visible right at the bottom of the page while still in the product carousel.

## Expected Result
A CTA "Select a Plan" should be visible when user scrolls down to the feature cards. 

## Evidence 
blueChew/desktop/ui/evidence/bug-003-1
blueChew/desktop/ui/evidence/bug-003-2