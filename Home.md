[Main App](https://trello.com/c/gKqRFB6U/25-lawlyticsappcom-production-app)

* Customers manage their sites via their account subdomain, e.g. john-doe-law.lawlyticsapp.com.

* After the onboarding process is complete, requests for a customer site (e.g. www.john-doe-law.com) are proxied through Cloudflare to lawlyticsapp.com. 

* SSL certificate management is handled by Cloudflare. 

(**Note:** SSL wildcard certificate for CMS app i.e. *.lawlyticsapp.com is served via Godaddy and uploaded on Heroku backend app. Only customer sites SSL are served via Cloudflare.)

---

[Admin App](https://trello.com/c/DZqaAn1E/27-adminlawlyticsappcom-production-app)

* Shares a database with the main app.

* Primarily used by staff to "login as" a customer. Staff can also see various metrics.

---

[Sandbox Apps](https://trello.com/c/EpyYA4s4/1011-superlyticsnet-spin-up-new-env-and-app)

* The engineering and product side uses sandbox apps to test and demo the most recent development changes. Previously, we only relied on marlytics.net for all testing and demoing purposes, which made the app unstable because of the continuous deployment of new features, bug fixes, and enhancements.

* We have now two separate sandbox apps - `marlytics.net` and `superlytics.net`.
    - **[superlytics.net](superlytics.net)**

        - superlytics.net is set up mainly for the first stage of deployment from the engineering side to sanity test the new development changes. It helps to maintain the stability of marlytics.net, by only deploying changes that have been well-tested and are stable on superlytics.net.
        - works on an anonymised production database dump.
        - Heroku app name - `marlytics`

    - **[marlytics.net](marlytics.net)**

        - marlytics.net is now stable and is mainly used by the product team to demo the app features and examine the latest stable changes that get deployed there.
        - works on an anonymised production database dump.
        - Heroku app name - `superlytics`

---

[Analytics App](https://trello.com/c/mR4fTHh3/20-wwwll-analyticscom-production-app)

* Receives visitor analytics via [ll-tracker.js](https://www.ll-analytics.com/assets/ll-tracker.js), which is a small script added to every customer site.

* Returns analytics data compiled for use in the main app (available at `/reports` within the customer account).

---

Reference: https://trello.com/c/q7McuRcz/65-our-architecture


