# BUG-050 - Accessibility Issues
## Type
Accessibility

## Severity
High

## Priority 
Medium 

## Environment
Mac OS - Chrome - Version 138.0.7204.184


## Description
When testing keyboard navigation on the testing site, I noticed that in the Supplement Cars once they're opened, the "X" button is not reachable by keyboard. 

## Steps
1. Go to testing site: https://get.bluechew.com/dailytad-product 
2. Scroll down to Supplement Cars
3. Using keyboard-tab, highlight a card. For example, Vitamin C
4. Press Enter
5. A popup with information on that supplement information is visible
6. Press the keyboard-tab 

## Actual Result 
Keyboard navigation continues outside of popup onto the next supplement card

## Expected Result
keyboard navigation should reach the "X" button within popup before moving to next Supplement card.

## Evidence 
blueChew/desktop/accessibility/evidence/bug-027-1