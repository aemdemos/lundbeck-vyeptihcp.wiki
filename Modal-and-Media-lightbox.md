## pages

* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modals/mvp-modal/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modals/real-stories-patient/joseph-real-vyepti-patient-modal
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modals/real-stories-patient/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modals/real-stories-patient/electra-real-vyepti-patient-modal
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modals/vyepti-dosing-and-administration-modal/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modals/stay-connected-modal/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modals/stay-connected-modal/enroll-vyepti-go-modal
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modal_videos/vyepti-dosing-and-administration-video/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modals/real-stories-patient/liquid-commercial-modal
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modals/watch-our-commercial-homepage/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/video/industry-therapeutic-update-video/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/video/introducing-vyepti/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/video/vyepti-dosing-and-administration-video/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/video/electra-patient-testimonial-video/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modal_videos/real-stories-patient/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modal_videos/real-stories-patient/electra-real-vyepti-patient-video
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modal_videos/real-stories-patient/liquid-commercial
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modal_videos/real-stories-patient/joseph-real-vyepti-patient-video
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modal_videos/watch-commercial-video/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modals/real-stories-patient/master2
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modals/mvp-modal/mvp-mentor-program-modal
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modals/eligibility-popup-modal/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/modal/chanci-home-page-modal/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/modal/electra-home-page-modal/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/video/master/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modal_videos/real-stories-patient/master2
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modals/orphan-modal-video/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/hcpbreakfree/modal/chanci-home-page-modal/master
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/efficacy-and-patient-outcomes
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/safety-and-tolerability
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/dosing-and-administration
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/why-iv-infusion
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/dtc_overhaul/modals/savings-and-support-popup-modal/master
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/real-vyepti-experience
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/access-vyepti
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/infusion-locator

### query
````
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
'vyeptidtc/components/mediaLightbox',
'vyeptihcp/components/content/mediaLightbox',
'vyeptidtc/components/VyeptiDTCOverhaul/mediaLightbox',
'lundbeck-common/components/content/common/video',
'vyeptihcp/components/content/hcp-breakfree/mediaLightbox',
'vyeptidtc/components/emailmodal',
'medicalinfo/components/interstitialmodal',
'vyeptidtc/components/interstitialmodal',
'vyeptihcp/components/content/hcp-breakfree/interstitialmodal',
'yeptidtc/components/VyeptiDTCOverhaul/popupinterstitialmodal',
'vyeptidtc/components/VyeptiDTCOverhaul/resourcemodal'
)
````

=========


Empty(old): 

* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modals/mvp-modal/master 
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modals/mvp-modal/mvp-mentor-program-modal
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modals/real-stories-patient/joseph-real-vyepti-patient-modal
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modals/real-stories-patient/electra-real-vyepti-patient-modal
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modals/real-stories-patient/master.html
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modals/real-stories-patient/liquid-commercial-modal
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modals/real-stories-patient/master2
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modals/vyepti-dosing-and-administration-modal/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modals/stay-connected-modal/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modals/stay-connected-modal/enroll-vyepti-go-modal
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modals/real-stories-patient/liquid-commercial-modal
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modals/watch-our-commercial-homepage/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modals/eligibility-popup-modal/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modal_videos/real-stories-patient/master2
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modals/orphan-modal-video/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/dtc_overhaul/modals/savings-and-support-popup-modal/master


***

Broken video 
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modal_videos/vyepti-dosing-and-administration-video/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modal_videos/real-stories-patient/liquid-commercial
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modal_videos/watch-commercial-video/master


***

Video 
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/video/industry-therapeutic-update-video/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/video/introducing-vyepti/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/video/vyepti-dosing-and-administration-video/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/video/electra-patient-testimonial-video/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modal_videos/real-stories-patient/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modal_videos/real-stories-patient/electra-real-vyepti-patient-video
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modal_videos/real-stories-patient/joseph-real-vyepti-patient-video
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/modal/chanci-home-page-modal/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/modal/electra-home-page-modal/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/video/master/master
* /content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/modal_videos/real-stories-patient/master2
* /content/experience-fragments/lundbeck/neurology/vyepti/vyeptihcp/hcpbreakfree/modal/chanci-home-page-modal/master


Example 
<img width="1000" height="auto" alt="Dawn C Buse" src="https://github.com/user-attachments/assets/8970be64-ccb6-4e7a-b857-d835f4e6016d" />

***

Modal (interstitial)

* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/efficacy-and-patient-outcomes
https://www.vyeptihcp.com/efficacy-and-patient-outcomes

* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/safety-and-tolerability
https://www.vyeptihcp.com/safety-and-tolerability

* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/infusion-locator
https://www.vyeptihcp.com/infusion-locator

Example:

<img width="1000" height="auto" alt="See access researces → view safecy   tolerabily →" src="https://github.com/user-attachments/assets/907ba407-a669-4580-97e1-2ec4e5bcb047" />

***

Modal (interstitial) +. Video 
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/dosing-and-administration
https://www.vyeptihcp.com/dosing-and-administration

* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/why-iv-infusion
https://www.vyeptihcp.com/why-iv-infusion

* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/access-vyepti
https://www.vyeptihcp.com/access-vyepti

Example:

<img width="1000" height="auto" alt="CON RAIN CATIONS" src="https://github.com/user-attachments/assets/e5770c69-fc02-4f1f-bed0-5630ea54a59a" />

***

Video ( columns?)
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/real-vyepti-experience
https://www.vyeptihcp.com/real-vyepti-experience

<img width="1000" height="auto" alt="image" src="https://github.com/user-attachments/assets/6a7ea27c-b583-4f3f-9cbb-1877319fe99f" />

***
modal
* /content/lundbeck/misc/medicalinfo/us/en/hcp/medical-inquiry-thank-you 

<img width="1000" height="auto" alt="image" src="https://github.com/user-attachments/assets/5c598d23-6451-4ca5-8556-f4dd47d595fb" />





