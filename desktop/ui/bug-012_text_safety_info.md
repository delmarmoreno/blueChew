# BUG-012 - Text is different for banner-text "Important Safety Information" 

## Type
UI - Content

## Severity
High

## Priority 
High

## Environment
Mac OS - Chrome - Version 138.0.7204.184
Mac OS - Safari - Version 16.6.1

## Description
When we scroll down on the reference site, we can notice that the text in the banner-text "Important Safety Information" is different in the testing site. The testing site contains less text than reference site for this component.

## Steps to Reproduce
1. Go to testing site: https://get.bluechew.com/dailytad-product 
2. Scroll down to banner-text "Important Safety Information" 

## Actual Result 
Current text: "A prescription will only be written if deemed appropriate after the digital consultation by the licensed medical provider." 

## Expected Result
Actual text: "A prescription will only be written if deemed appropriate after the digital consultation by the licensed medical provider. The featured products include compounded products which have not been approved by the FDA. The FDA does not verify the safety or effectiveness of compounded drugs." 

## Evidence 
blueChew/desktop/ui/evidence/bug-012-1
