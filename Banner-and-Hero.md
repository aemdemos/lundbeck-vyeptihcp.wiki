## Page paths

* /content/experience-fragments/lundbeck/neuro/northera/northera/hero-banner/hero-banner
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/hero-banner/experience-a-default
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/hero-banner/experience-b
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/dtc_overhaul/home-predcribed/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/dtc_overhaul/home-unprescribed/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/dtc_overhaul/home-default/master
* /content/lundbeck/neurology/onfi/onfi/en/pages/home
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/home
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/efficacy-and-patient-outcomes
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/safety-and-tolerability
* /content/lundbeck/misc/medicalinfo/us/en/patient/home
* /content/lundbeck/misc/medicalinfo/us/en/hcp/search-results
* /content/lundbeck/misc/medicalinfo/us/en/hcp/products
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/dosing-and-administration
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/why-iv-infusion
* /content/lundbeck/misc/medicalinfo/us/en/hcp/home
* /content/lundbeck/misc/medicalinfo/us/en/hcp/medical-inquiry
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/real-vyepti-experience
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/access-vyepti

query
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
'medicalinfo/components/banner',  
'onfi/components/content/banner',  
'vyeptidtc/components/VyeptiDTCOverhaul/homeBanner',  
'vyeptidtc/components/VyeptiDTCOverhaul/sub-banner',  
'vyeptidtc/components/VyeptiDTCOverhaul/errorBanner',
'medicalinfo/components/section-banner',
'lundbeck-common/components/content/common/herocomponent',
'vyeptihcp/components/content/hcp-breakfree/herocomponent',
'lundbeck-common/components/content/heroimage'
)
```
## Random Hero Banner (container)

/content/lundbeck/neurology/northera/northera/en/home

That's the only page. The component path is lundbeck-common/components/core/wcm/random-hero.

--


