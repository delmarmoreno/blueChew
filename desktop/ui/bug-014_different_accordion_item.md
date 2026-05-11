# BUG-014 - Different accordion item

## Type
UI - Content 

## Severity
Medium

## Priority 
Medium 

## Environment
Mac OS - Chrome - Version 138.0.7204.184
Mac OS - Safari - Version 16.6.1

## Description
In the FAQ accordion, we can see that in the default items, we have different content items between testing site and the reference site. 

## Steps to Reproduce
1. Go to testing site: https://get.bluechew.com/dailytad-product 
2. Scroll down to FAQ accordion

## Actual Result 
Currently, this is the title and text of the wrong accordion: 
"How much does a plan with BlueChew cost? (Item Title)

BlueChew plans start as low as $20/month. The exact cost depends on which active ingredient you choose (SIL, TAD, or VAR), the dosage strength, and the number of tablets in your monthly subscription. We offer flexible plans to fit different needs and budgets. Visit our plans page for detailed pricing information." 

## Expected Result
Accordion item should have this information: 
"Important Safety Information (Item title)

Do not take Sildenafil (sildenafil citrate), Tadalafil, or Vardenafil if you take medication containing nitrates or guanylate cyclase stimulators for pulmonary hypertension as this could cause an unsafe drop in blood pressure. If you are allergic to Sildenafil, Tadalafil, or Vardenafil or any ingredients contained in these medications, do not consume BLUECHEW. Discuss your health with your provider to ensure that you are healthy enough for sex. If you experience chest pain, dizziness, or nausea during sex, seek immediate medical help. Sildenafil, Tadalafil, and Vardenafil can cause serious side effects.

Some side effects include:

An erection lasting more than 4 hours. If you experience a prolonged erection, seek immediate medical attention as this can cause permanent damage if left untreated.
Sudden vision loss in one or both eyes. This can be a sign of a serious eye problem. Stop taking the medication and call your healthcare provider right away if you experience these symptoms.
Sudden hearing decrease, hearing loss, ringing in their ears (tinnitus) or dizziness. If you experience these symptoms, stop taking the medication and contact a healthcare provider right away.
Before taking BlueChew® inform your healthcare provider if you:
Have or have had heart problems such as a heart attack, irregular heartbeat, angina, chest pain, narrowing of the aortic valve, or heart failure
Have had heart surgery within the last 12 months
Have pulmonary hypertension
Have had a stroke
Have low blood pressure or high blood pressure that is not controlled
Have a deformed penis shape
Have had an erection that lasted for more than 4 hours
Have problems with your blood cells such as sickle cell anemia, multiple myeloma, or leukemia
Have retinitis pigmentosa, a rare genetic (runs in families) eye disease
Have ever had severe vision loss, including an eye problem called NAION
Have bleeding problems
Have or have had stomach ulcers
Have liver problems
Have kidney problems or currently undergoing dialysis treatment
Have any other medical conditions
Tell your healthcare provider about all the medicines you take, including prescription and over-the-counter medicines, vitamins, and herbal supplements.

Sildenafil, Tadalafil, and Vardenafil may affect how other medicines work, and other medicines may affect how these medications work, causing side effects. Please inform your healthcare provider if you take any of the following:

Nitrates- Guanylate cyclase stimulators such as Adempas (riociguat)
Alpha-blockers such as Hytrin (terazosin HCl), Flomax (tamsulosin HCl), Cardura (doxazosin mesylate), Minipress (prazosin HCl), Uroxatral (alfuzosin HCl), Jalyn (dutasteride and tamsulosin HCl), or Rapaflo (silodosin).
HIV protease inhibitors, such as ritonavir (Norvir), indinavir sulfate (Crixivan), saquinavir (Fortovase or Invirase), or atazanavir sulfate (Reyataz)
Some types of oral antifungal medicines, such as ketoconazole (Nizoral) and itraconazole (Sporanox)
Some types of antibiotics, such as clarithromycin (Biaxin), telithromycin (Ketek), or erythromycin
Other medicines that treat high blood pressure
Other medicines or treatments for ED
Sildenafil, tadalafil, and vardenafil should not be used with REVATIO or with other PAH treatments containing sildenafil, tadalafil, vardenafil, or any other PDE5 inhibitors (such as Adcirca tadalafil)

Sildenafil, tadalafil, and vardenafil do not protect against sexually transmitted diseases, including HIV.

The most common side effects of sildenafil, tadalafil, and vardenafil include headache, flushing, runny nose, congestion, throat or nose irritation, back pain, muscle pain, upset stomach, and heartburn.

INDICATION

Sildenafil, Tadalafil, and Vardenafil are FDA-approved prescription medications for erectile dysfunction (ED) and are also prescribed off-label for other conditions.

Read More(hyperlink:https://bluechew.com/safety-info)"

## Evidence 
blueChew/desktop/ui/evidence/bug-014-1
