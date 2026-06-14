## page paths
### Carousels:
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/tab/chronic/primary-endpoint/primary-endpoint
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/tab/powerful-response/PRIMARY-ENDPOINT/master
* /content/experience-fragments/lundbeck/neuro/northera/northera/hero-banner/hero-banner
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/tab/powerful-response/Sustained-Improvement/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/tab/powerful-response/powerful-response(100percentage)/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/tab/powerful-response/powerful-Response(month1)/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/tab/powerful-response/POWERFUL-75-RESPONSE/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/tab/powerful-response/POWERFUL-50-RESPONSE/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/tab/powerful-response/FAST-BENEFIT-AS-SOON-AS-DAY-1/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/tab/chronic/powerfulresponse(months0)/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/tab/chronic/POWERFUL-50-RESPONSE0/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/tab/chronic/powerful-Response(month1)/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/tab/chronic/patient-reported-outcome/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/tab/chronic/fast-benefit-as-soon-as-day-1/fast-benefit-as-soon-as-day-1
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/tab/chronic/powerful-100-response/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/tab/chronic/sustained-improvement/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/tab/chronic/sustained-reduced/master

### Quote card carousel:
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
'lundbeck-common/components/core/wcm/carousel',
'vyeptihcp/components/content/carousel',
'vyeptidtc/components/VyeptiDTCOverhaul/quotescardcarousel'
)
```

***

# Assessment

## Pending review

class="carouselcontent"

<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/64111c53-a5cd-4480-b03f-c8d3ef655211" />

* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/tab/chronic/primary-endpoint/primary-endpoint
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/tab/powerful-response/PRIMARY-ENDPOINT/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/tab/powerful-response/Sustained-Improvement/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/tab/powerful-response/powerful-response(100percentage)/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/tab/powerful-response/powerful-Response(month1)/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/tab/powerful-response/POWERFUL-75-RESPONSE/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/tab/powerful-response/POWERFUL-50-RESPONSE/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/tab/powerful-response/FAST-BENEFIT-AS-SOON-AS-DAY-1/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/tab/chronic/powerfulresponse(months0)/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/tab/chronic/POWERFUL-50-RESPONSE0/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/tab/chronic/powerful-Response(month1)/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/tab/chronic/patient-reported-outcome/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/tab/chronic/fast-benefit-as-soon-as-day-1/fast-benefit-as-soon-as-day-1
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/tab/chronic/powerful-100-response/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/tab/chronic/sustained-improvement/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/tab/chronic/sustained-reduced/master

## Carousel with empty slides
<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/6702a762-e35c-4695-87ef-b7ffa3a038f0" />
* /content/experience-fragments/lundbeck/neuro/northera/northera/hero-banner/hero-banner

## Quote card carousel  - carousel with a quote icon, title, text and link button

<img width="100%" height="auto" alt="image" src="https://github.com/user-attachments/assets/c0590b63-a86d-4ff6-8094-25177a0a938c" />

* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/dtc_overhaul/vyepti-homepage-banner/unprescribed
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/dtc_overhaul/vyepti-homepage-banner/prescribed
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/dtc_overhaul/vyepti-homepage-banner/default

Here is an example of when there is just 1:
https://www.vyepti.com/real-life-impact

<img width="500" height="690" alt="image" src="https://github.com/user-attachments/assets/569b54d2-ad44-4b3f-ba74-f2b379e167fc" />
