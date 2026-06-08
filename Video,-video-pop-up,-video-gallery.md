## Pages
* /content/lundbeck/neurology/onfi/onfi/en/pages/home/guides/planning-for-lgs
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modal_videos/vyepti-dosing-and-administration-video/master
* /content/experience-fragments/lundbeck/neuro/northera/northera/lavernes-experience-with-northera/lavernes-experience-with-northera
* /content/experience-fragments/lundbeck/neuro/northera/northera/why-i-prescribe-northera/why-i-prescribe-northera
* /content/experience-fragments/lundbeck/neuro/northera/northera/my-dad-story/my-dad-story
* /content/experience-fragments/lundbeck/neuro/northera/northera/advice-to-others/advice-to-others
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/video/industry-therapeutic-update-video/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/video/introducing-vyepti/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/video/vyepti-dosing-and-administration-video/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/video/electra-patient-testimonial-video/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modal_videos/real-stories-patient/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modal_videos/real-stories-patient/electra-real-vyepti-patient-video
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modal_videos/real-stories-patient/liquid-commercial
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modal_videos/real-stories-patient/joseph-real-vyepti-patient-video
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modal_videos/watch-commercial-video/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/video/master/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modal_videos/real-stories-patient/master2
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modal_videos/orphan-modal-video/master
* /content/lundbeck/neurology/onfi/onfi/en/pages/home/about-onfi/dosing
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/hcpbreakfree/video/master/master
* /content/lundbeck/neurology/onfi/onfi/en/pages/home/onfi-savings-resources-and-support/asking-for-onfi-by-name
* /content/lundbeck/neurology/onfi/onfi/en/pages/home/lennox-gastaut-syndrome
* /content/lundbeck/neurology/onfi/onfi/en/pages/home/about-onfi
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/dosing-and-administration
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/why-iv-infusion
* /content/lundbeck/neurology/northera/northera/en/home/symptomatic-neurogenic-orthostatic-hypotension
* /content/lundbeck/neurology/northera/northera/en/home/about-northera/how-northera-works
* /content/lundbeck/neurology/northera/northera/en/home/about-northera/real-experiences-with-northera
* /content/lundbeck/neurology/northera/northera/en/home/about-northera/taking-northera
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/real-vyepti-experience
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/access-vyepti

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
'brightcove/components/content/brightcoveplayer',
'vyeptidtc/components/video',
'lundbeck-common/components/content/common/video',
'lundbeck-common/components/content/common/video',
'vyeptihcp/components/content/hcp-breakfree/video',
'onfi/components/content/video-gallery',
'onfi/components/content/videoimage',
'neuro/northera/components/content/videopopup',
'neuro/northera/components/content/videothumbnail'
)
```
