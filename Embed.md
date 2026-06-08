## pages
There are only 3
* /content/lundbeck/neurology/vyepti/vyeptihcp/en_us/coverage-finder
* /content/lundbeck/neurology/vyepti/vyepti/en_us/vyepti-insurance-coverage

### /content/lundbeck/neurology/vyepti/vyepti/en_us/home
<img width="1313" height="841" alt="image" src="https://github.com/user-attachments/assets/6961b613-ec7a-46a3-a2b6-b0828c9bf87a" />
I meant to say Adobe Target in my screenshot.
Code used for this:

```
<!--Start - Embed code -->
<div data-mbox-id="vyepti-banner-swap" id="vyepti-banner-swap" class="cmp__personalized-content-area"></div>

<script type="text/javascript">
    function fetchExperienceFragment(path, callback) {
        var xhr = new XMLHttpRequest();
        xhr.open('GET', path, true);
        xhr.onreadystatechange = function() {
            if (xhr.readyState === 4 && xhr.status === 200) {
                callback(xhr.responseText);
            }
        };
        xhr.send();
    }

    function fetchPersonalizedContentFromTarget(mbox, params, selector, defaultContent) {
        if (adobe?.target) {
            adobe.target.getOffer({
                "mbox": mbox,
                "params": params,
                "success": function (offer) {
                    document.querySelector(selector).innerHTML = offer[0].content;
                },
                "error": function (status, error) {
                    console.log('Error', status, error);
                    // Load default content if there is an error
                    document.querySelector(selector).innerHTML = defaultContent;
                }
            });
        } else {
            // Load default content if Adobe Target is not available
            document.querySelector(selector).innerHTML = defaultContent;
        }
    }

    /**
     * wait for adobe object to come available.
     */
    function waitFor(variable, callback) {
        var interval = setInterval(function () {
            if (window[variable]) {
                clearInterval(interval);
                callback();
            }
        }, 200);
    }

    /**
     * Read the cookie
     */
    function getCookie(cookieName) {
        let name = cookieName + "=";
        let decodedCookie = decodeURIComponent(document.cookie);
        let ca = decodedCookie.split(';');
        for (let i = 0; i < ca.length; i++) {
            let c = ca[i];
            while (c.charAt(0) == ' ') {
                c = c.substring(1);
            }
            if (c.indexOf(name) == 0) {
                return c.substring(name.length, c.length);
            }
        }
        return "";
    }

    /**
     * Personalization parameters.
     */
    const getPersonalizationParams = () => {
        const params = getCookie("prescriptionStatus") ? { "isPrescribedUser": getCookie("prescriptionStatus") } : '';
        return params;
    };

    /**
     * Initialize
     */
    const init = () => {
        // as we are loading the launch library asynchronously and Target extension getting added on Page Top,
        // we will have to wait til the Target library loads.
        waitFor('adobe', function () {
            const personalizedContentAreaElement = document.querySelector('.cmp__personalized-content-area');
            const mboxId = personalizedContentAreaElement.dataset.mboxId;
            const mboxCSSSelector = `#${personalizedContentAreaElement.id}`;
            const experienceFragmentPath = '/content/experience-fragments/lundbeck/neurology/vyepti/vyepti/dtc/dtc_overhaul/vyepti-homepage-banner/default/_jcr_content/root.html';
            
            fetchExperienceFragment(experienceFragmentPath, function(defaultContent) {
                fetchPersonalizedContentFromTarget(mboxId, getPersonalizationParams(), mboxCSSSelector, defaultContent);
            });
        });
    }

    window.addEventListener("DOMContentLoaded", init());
</script>

<!--End - Embed code-->
```

## Component paths
/apps/vyeptihcp/components/content/hcp-breakfree/embedhtml
/apps/vyeptidtc/components/VyeptiDTCOverhaul/embedhtml
/apps/lundbeck-common/components/content/embedhtml