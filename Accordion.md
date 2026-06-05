
## paths matching

* /content/lundbeck/neurology/sabril/sabril/en/pages/home/about/taking-sabril
* /content/experience-fragments/lundbeck/neuro/northera/northera/lavernes-experience-with-northera/lavernes-experience-with-northera
* /content/experience-fragments/lundbeck/neuro/northera/northera/why-i-prescribe-northera/why-i-prescribe-northera
* /content/experience-fragments/lundbeck/neuro/northera/northera/my-dad-story/my-dad-story
* /content/experience-fragments/lundbeck/neuro/northera/northera/advice-to-others/advice-to-others
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/efficacy-and-patient-outcomes
* /content/lundbeck/neurology/northera/northera/en/home/symptomatic-neurogenic-orthostatic-hypotension
* /content/lundbeck/neurology/northera/northera/en/home/about-northera/how-northera-works
* /content/lundbeck/neurology/northera/northera/en/home/about-northera/taking-northera
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/real-vyepti-experience
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/access-vyepti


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
