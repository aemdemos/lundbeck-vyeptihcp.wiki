## Pages

* /content/lundbeck/neurology/vyepti/vyepti/en_us/what-to-expect

* /content/lundbeck/neurology/onfi/onfi/en/pages/home/healthcare-professionals (there's only 1 "tab" named "PRIMARY ENDPOINT" that doesn't need to be a tab) https://www.onfi.com/healthcare-professionals
<img width="710" height="459" alt="image" src="https://github.com/user-attachments/assets/e0cae187-a47f-42d9-a7aa-a686a9c3af5d" />

* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/efficacy-and-patient-outcomes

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
'vyeptihcp/components/content/hcp-breakfree/tab',
'vyeptidtc/components/VyeptiDTCOverhaul/aboutTab',
'onfihcp/components/content/tab'
)
```


* /content/lundbeck/neurology/vyepti/vyepti/en_us/what-to-expect (https://www.vyepti.com/what-to-expect)

<img width="1000" height="auto" alt="image" src="https://github.com/user-attachments/assets/52d1c24e-4219-4b75-a8e6-a93fd913194c" />

***

Tabs with accordion and card 

* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/efficacy-and-patient-outcomes
(https://www.vyeptihcp.com/efficacy-and-patient-outcomes) 

***

Header tabs?
* /content/lundbeck/neurology/onfi/onfi/en/pages/home/healthcare-professionals
(https://www.onfi.com/healthcare-professionals)

<img width="1000" height="auto" alt="image" src="https://github.com/user-attachments/assets/28cfd212-6787-4a7a-92e4-184804393e46" />
