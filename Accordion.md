
## paths matching

* /content/lundbeck/neurology/sabril/sabril/en/pages/home/about/taking-sabril
* /content/lundbeck/neurology/vyepti/vyeptihcp/language-masters/en/efficacy-and-patient-outcomes
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/efficacy-and-patient-outcomes
* /content/lundbeck/neurology/vyepti/vyeptihcp/language-masters/en/real-vyepti-experience
* /content/lundbeck/neurology/northera/northera/en/home/symptomatic-neurogenic-orthostatic-hypotension
* /content/lundbeck/neurology/northera/northera/en/home/about-northera/how-northera-works
* /content/lundbeck/neurology/northera/northera/en/home/about-northera/taking-northera
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/real-vyepti-experience
* /content/lundbeck/neurology/vyepti/vyeptihcp/language-masters/en/access-vyepti
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/access-vyepti
* /content/lundbeck/neurology/vyepti/vyepti/language-masters/en/financial-assistance
* /content/lundbeck/neurology/vyepti/vyepti/language-masters/en/vyepti-faq
* /content/lundbeck/neurology/vyepti/vyepti/language-masters/en/downloadable-resources
* /content/lundbeck/neurology/vyepti/vyepti/en_us/financial-assistance
* /content/lundbeck/neurology/vyepti/vyepti/en_us/downloadable-resources


In crxde, used /content/lundbeck/neurology as the path, with this query:

```
  SELECT page.[jcr:path]  
FROM [cq:Page] AS page  
INNER JOIN [cq:PageContent] AS content  
ON ISCHILDNODE(content, page)  
INNER JOIN [nt:base] AS comp  
ON ISDESCENDANTNODE(comp, content)  
WHERE ISDESCENDANTNODE(page, '/content/lundbeck/neurology')  
AND NAME(content) = 'jcr:content'  
AND comp.[sling:resourceType] IN (  
'sabril/components/content/accordion',  
'lundbeck-common/components/core/wcm/accordion',  
'vyeptihcp/components/content/hcp-breakfree/accordion',  
'vyeptidtc/components/accordion',  
'vyeptidtc/components/VyeptiDTCOverhaul/accordion'  
)
```
* /content/lundbeck/neurology/vyepti/vyepti/en_us/vyepti-faq