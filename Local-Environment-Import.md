# Local Environment Import

---

## Troubleshooting

### Fix ERR_TOO_MANY_REDIRECTS

<img src="https://kinsta.com/wp-content/uploads/2018/01/ERR_TOO_MANY_REDIRECTS-error-in-chrome.png" width="700" alt="Screenshot of Google Chrome browser displaying an error.">

- 1 - Clear browser data (suggested time range: 24 hours).
- 2 - Delete Cookies on that specific site where this issue is happening.
- 3 - Flush DB cache:
    - 3.1 - `vagrant ssh`
    - 3.2 - Navigate to the very top level of your VM: `cd ../../..`
    - 3.3 - Access to the site where you are having the issue
    - 3.4 - `wp cache flush`
- 4 - Check HTTP to HTTPS Redirects on the following tables:
    - wp_options - `siteurl` & `home` (http should be included)
    - wp_site - domain (url without http)
    - wp_sitemeta - `siteurl` (http should be included)
- 5 - Confirm local domain are correct on `wp_blogs` table.

Helpful links:
- [How to Fix ERR_TOO_MANY_REDIRECTS on Your WordPress Site](https://kinsta.com/blog/err_too_many_redirects/)
- [How to Fix err_too_many_redirects in WordPress](https://www.hostinger.com/tutorials/how-to-fix-err-too-many-redirects#1-Deleting-Browser-Data)

### Fix redirect to the production environment
An issue you might run into when importing a site from production (or any other environment) to your local, is the your local URL redirecting to the source environment URL. To fix this try the following in Google Chrome:
- Open a new tab (_not_ in incognito mode).
- Open the dev console before doing going to any URL.
- Under the **Network** tab, make sure the "disable cache" option is checked.
- Go to your local environment's admin URL `{local-url.loc/wp-admin/}`.
- If this does not redirect, log in.
- Navigate to the Settings -> Permalinks settings page.
- Save/update settings without actually changing anything.
