
## paths matching

* /content/lundbeck/neurology/sabril/sabril/en/pages/home/about/taking-sabril.html
* /content/experience-fragments/lundbeck/neuro/northera/northera/lavernes-experience-with-northera/lavernes-experience-with-northera.html
* /content/experience-fragments/lundbeck/neuro/northera/northera/why-i-prescribe-northera/why-i-prescribe-northera.html
* /content/experience-fragments/lundbeck/neuro/northera/northera/my-dad-story/my-dad-story.html
* /content/experience-fragments/lundbeck/neuro/northera/northera/advice-to-others/advice-to-others.html
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/efficacy-and-patient-outcomes.html
* /content/lundbeck/neurology/northera/northera/en/home/symptomatic-neurogenic-orthostatic-hypotension.html
* /content/lundbeck/neurology/northera/northera/en/home/about-northera/how-northera-works.html
* /content/lundbeck/neurology/northera/northera/en/home/about-northera/taking-northera.html
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/real-vyepti-experience.html
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/access-vyepti.html
* /content/lundbeck/neurology/vyepti/vyepti/en_us/vyepti-mvp-enrollment.html


In crxde, used this sql2 query:

```
SELECT page.[jcr:path]
FROM [cq:Page] AS page
INNER JOIN [cq:PageContent] AS content
  ON ISCHILDNODE(content, page)
INNER JOIN [nt:base] AS comp
  ON ISDESCENDANTNODE(comp, content)
WHERE (
    ISDESCENDANTNODE(page, '/content/lundbeck/neurology/onfi/onfi')
    OR ISDESCENDANTNODE(page, '/content/lundbeck/misc/medicalinfo/us/en')
    OR ISDESCENDANTNODE(page, '/content/lundbeck/neurology/northera/northera')
    OR ISDESCENDANTNODE(page, '/content/lundbeck/neurology/sabril')
    OR ISDESCENDANTNODE(page, '/content/lundbeck/neurology/xenazine')
    OR ISDESCENDANTNODE(page, '/content/lundbeck/neurology/vyepti/vyeptihcp/en_us')
    OR ISDESCENDANTNODE(page, '/content/lundbeck/misc/medicalinfo/us/en')
    OR ISDESCENDANTNODE(page, '/content/experience-fragments/lundbeck/neurology/vyepti')
    OR ISDESCENDANTNODE(page, '/content/experience-fragments/lundbeck/neuro/northera/northera')
  )
  AND NAME(content) = 'jcr:content'
  AND comp.[sling:resourceType] IN (
    'sabril/components/content/accordion',
    'lundbeck-common/components/core/wcm/accordion',
    'vyeptihcp/components/content/hcp-breakfree/accordion',
    'vyeptidtc/components/accordion',
    'vyeptidtc/components/VyeptiDTCOverhaul/accordion'
  )
```




video + accordion 

* /content/experience-fragments/lundbeck/neuro/northera/northera/lavernes-experience-with-northera/lavernes-experience-with-northera
* /content/experience-fragments/lundbeck/neuro/northera/northera/why-i-prescribe-northera/why-i-prescribe-northera
* /content/experience-fragments/lundbeck/neuro/northera/northera/advice-to-others/advice-to-others.html
* /content/experience-fragments/lundbeck/neuro/northera/northera/my-dad-story/my-dad-story.html
* /content/lundbeck/neurology/northera/northera/en/home/symptomatic-neurogenic-orthostatic-hypotension
* /content/lundbeck/neurology/northera/northera/en/home/about-northera/how-northera-works.html
* /content/lundbeck/neurology/northera/northera/en/home/about-northera/taking-northera.html

Example : 
<img width="1000" height="auto" alt="Text Bil - Parkinson&#39;s disease patient with symptomatic nOH" src="https://github.com/user-attachments/assets/bf8efcac-3261-4fe1-a0c0-31ab4bbf32fb" />


***
 

* /content/lundbeck/neurology/sabril/sabril/en/pages/home/about/taking-sabril

<img width="1000" height="auto" alt="Sabril" src="https://github.com/user-attachments/assets/35f62ce4-2151-43c1-b62a-16207784d66b" />

***

Tabs with accordion and card

* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/efficacy-and-patient-outcomes

<img width="1000" height="auto" alt="300 mg dara" src="https://github.com/user-attachments/assets/0290cbd9-108e-4717-9146-03a911890357" />

***

* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/real-vyepti-experience.html

<img width="1000" height="auto" alt="Which infusion option is best for your practice and patients" src="https://github.com/user-attachments/assets/f51277fd-e6b3-4874-a577-345e0ab0a77f" />

<img width="1000" height="auto" alt="Sample letter quite" src="https://github.com/user-attachments/assets/6dfb7699-bf8a-4fb1-96f1-b49d32aa8a5b" />


