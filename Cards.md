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
* /content/lundbeck/neurology/sabril/sabril/en/pages/home

## vyepti.com home page
https://www.vyepti.com/
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/dtc_overhaul/vyepti-homepage-banner/unprescribed
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/dtc_overhaul/vyepti-homepage-banner/prescribed
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/dtc_overhaul/vyepti-homepage-banner/default

### card (no image) 
When there is only 1 card, on desktop it is 100% wide:
<img width="1165" height="232" alt="image" src="https://github.com/user-attachments/assets/e6d70ca7-458a-45bd-a2bf-77d96e958531" />

When there are 2, they are 50% wide on desktop:
<img width="990" height="399" alt="image" src="https://github.com/user-attachments/assets/65568765-43e1-4acd-bc44-51fceeca4375" />


<img width="1000" height="249" alt="image" src="https://github.com/user-attachments/assets/201a99b3-37c4-43bf-b0e8-2495f4c0f4a6" />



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