## Pages

* /content/experience-fragments/lundbeck/neuro/northera/northera/hero-banner/hero-banner
* /content/lundbeck/neurology/northera/northera/en/home/patient-support/every-patient-story-matters/thank-you
* /content/lundbeck/neurology/northera/northera/en/home/error-pages/500
* /content/lundbeck/neurology/northera/northera/en/home/error-pages/404
* /content/lundbeck/neurology/northera/northera/en/home/symptomatic-neurogenic-orthostatic-hypotension-survey/results/thank-you
* /content/lundbeck/neurology/sabril/sabril/en/pages/home/sabril-for-refractory-complex-partial-seizures
* /content/lundbeck/neurology/northera/northera/en/home/patient-support/stay-informed/thank-you
* /content/lundbeck/neurology/northera/northera/en/home/symptomatic-neurogenic-orthostatic-hypotension-survey/results/email
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/home
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/efficacy-and-patient-outcomes
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/safety-and-tolerability
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/thank-you
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/dosing-and-administration
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/why-iv-infusion
* /content/lundbeck/neurology/sabril/sabril/en/pages/home/sabril-for-infantile-spasms
* /content/lundbeck/neurology/northera/northera/en/home/site-map
* /content/lundbeck/neurology/northera/northera/en/home/symptomatic-neurogenic-orthostatic-hypotension
* /content/lundbeck/neurology/northera/northera/en/home/find-a-neurogenic-orthostatic-hypotension-specialist
* /content/lundbeck/neurology/northera/northera/en/home/patient-support
* /content/lundbeck/neurology/northera/northera/en/home/about-northera/real-experiences-with-northera
* /content/lundbeck/neurology/northera/northera/en/home/about-northera/taking-northera
* /content/lundbeck/neurology/northera/northera/en/home/patient-support/every-patient-story-matters
* /content/lundbeck/neurology/northera/northera/en/home/patient-support/your-northera-prescription
* /content/lundbeck/neurology/northera/northera/en/home
* /content/lundbeck/neurology/northera/northera/en/home/symptomatic-neurogenic-orthostatic-hypotension-survey/results
* /content/lundbeck/neurology/northera/northera/en/home/patient-support/paying-for-northera
* /content/lundbeck/neurology/northera/northera/en/home/patient-support/coverage-for-northera
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/real-vyepti-experience
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/coverage-finder
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/404
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/access-vyepti
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/infusion-locator
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/dtc_overhaul/vyepti-homepage-banner/unprescribed
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/dtc_overhaul/vyepti-homepage-banner/prescribed
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/dtc_overhaul/vyepti-homepage-banner/default

### query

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
'lundbeck-common/components/core/wcm/teaser',
'vyeptidtc/components/VyeptiDTCOverhaul/teaser',
'vyeptihcp/components/content/hcp-breakfree/teaser',
'lundbeck-common/components/core/wcm/title',
'lundbeck-common/components/content/titleimage'
)
```