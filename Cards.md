## page list

* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/tab/Safety/after-treatement/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/tab/Safety/during-treatement/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/tab/Safety/safety/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/forms/vyepti-go-form/master1
* /content/lundbeck/misc/medicalinfo/us/en/patient/errors/404
* /content/lundbeck/misc/medicalinfo/us/en/hcp/errors/404
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/home-page-carousel/image-4-carousel1
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/home-page-carousel/image-3-carousel
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/home-page-carousel/image-2-carousel
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/home-page-carousel/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/savings-and-support-tab/master-old
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/savings-and-support-tab/support-program
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/thank-you-pages/mvp-and-vyepti-go-thank-you
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/thank-you-pages/stay-connected-thank-you
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/thank-you-pages/mvp-thank-you
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/thank-you-pages/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/thank-you-pages/mvp-mentor-program-thank-you
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/forms/eligibility-popup/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/tab/powerful-response/powerful--efficacy-summary/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/tab/chronic/powerful--chronic-efficacy-summary/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/savings-and-support-tab/master
* /content/lundbeck/neurology/sabril/sabril/en/pages/home/prescribing-sabril
* /content/lundbeck/neurology/xenazine/xenazine/en/pages/consumer
* /content/lundbeck/neurology/xenazine/xenazine/en/pages/consumer/hcp
* /content/lundbeck/neurology/onfi/onfi/en/pages/home/onfi-savings-resources-and-support/paying-for-onfi
* /content/lundbeck/neurology/onfi/onfi/en/pages/home/onfi-savings-resources-and-support
* /content/lundbeck/misc/medicalinfo/us/en/patient/home
* /content/lundbeck/misc/medicalinfo/us/en/hcp/medical-inquiry-thank-you
* /content/lundbeck/misc/medicalinfo/us/en/hcp/home
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/dtc_overhaul/vyepti-homepage-banner/unprescribed
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/dtc_overhaul/vyepti-homepage-banner/prescribed
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/dtc_overhaul/vyepti-homepage-banner/default
* /content/lundbeck/neurology/sabril/sabril/en/pages/home

### Query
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
'vyeptidtc/components/VyeptiDTCOverhaul/bgcardparsys',   
'vyeptidtc/components/VyeptiDTCOverhaul/narrowCardCta',
'lundbeck-common/components/content/common/imagetext',
'medicalinfo/components/imagetext',
'vyeptidtc/components/imagetext',
'lundbeck-common/components/content/imagetext',
'wcm/foundation/components/textimage',
'neuro/xenazin/components/card',
'vyeptidtc/components/VyeptiDTCOverhaul/ugcRibbonCard'
)
```