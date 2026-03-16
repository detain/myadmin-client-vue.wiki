### Page Status

* Working status does not include the export/sorting related options on the view service list type pages

| Url                             | Working | API Call | API Spec | Breadcrum |
|---------------------------------|---------|----------|----------|-----------|
| /register                       | [x]     | [ ]      | [ ]      |           |
| /pay/:method/:invoices          | [ ]     | [x]      | [x]      | [ ]       |

### TODO Road-Map

* **1.0-beta** MileStone
  * [x] update response codes to match table below
  * [ ] loading / no entries messages
  * services list pages
    * datatables or equivalent
      * [x] filtering
      * [x] sorting
      * [x] pagination
      * [x] print
      * [ ] export
* **1.0-stable** Milestone
  * [ ] use [vue-fontawesome](https://docs-v5.fontawesome.com/web/use-with/vue/add-icons) to load the [icons](https://fontawesome.com/v5/search?ic=free-collection) to improve size

  * [x] setup GitHub actions and hooks for automated testing
  * [ ] make sure affiliate tracking still works
  * [ ] analytics
  * [ ] minimize API fields in requests/responses and filter them for security
  * [ ] API finalized
* Future Tasks
  * [ ] move type definitions into /types?
  * [ ] utilize the form validation stuff
  * [ ] replace jquery type calls with built in template handling and such
  * [ ] bs5/adminlte4 https://github.com/coliff/bootstrap-5-migrate-tool/blob/main/gulpfile.js  https://gist.github.com/Juan-escobar94/f76535a1264ac6f7251c643af50c184d

### Links

* [Debugging | electron-vite](https://electron-vite.org/guide/debugging)
* [Capacitor Plugins | Capacitor Documentation](https://capacitorjs.com/docs/plugins)
* [Common Errors | Guide | Vitest](https://vitest.dev/guide/common-errors.html)
* [TypeScript with Composition API | Vue.js](https://vuejs.org/guide/typescript/composition-api.html)
* [defineColadaLoader() | Vue Router](https://router.vuejs.org/data-loaders/colada/)
* [Quick Start | Pinia Colada](https://pinia-colada.esm.dev/quick-start.html)
* [Introduction | Pinia](https://pinia.vuejs.org/introduction.html)
* [Lazy loading | Vue I18n](https://vue-i18n.intlify.dev/guide/advanced/lazy)

### Completed Pages

| Url                             | Working | API Call | API Spec | Breadcrum |
|---------------------------------|---------|----------|----------|-----------|
| /                               | [x]     | [x]      | [x]      | [x]       |
| /login                          | [x]     | [x]      | [x]      |           |
| /sudo/:sessionId                | [x]     |          |          |           |
| /account/info                   | [x]     | [x]      | [x]      | [x]       |
| /account/pass                   | [x]     | [x]      | [x]      | [x]       |
| /account/settings               | [x]     |          |          | [x]       |
| /account/username               | [x]     | [x]      | [x]      | [x]       |
| /cart                           | [x]     | [x]      | [x]      | [x]       |
| /cart/::iids                    | [x]     | [x]      | [x]      | [x]       |
| /prepays                        | [x]     | [x]      | [x]      | [x]       |
| /invoices                       | [x]     | [x]      | [x]      | [x]       |
| /payment_types                  | [x]     | [x]      | [x]      | [x]       |
| /tickets                        | [x]     | [x]      | [x]      | [x]       |
| /tickets/new                    | [x]     | [x]      | [x]      | [x]       |
| /tickets/:id                    | [x]     | [x]      | [x]      | [x]       |
| /dns                            | [x]     | [x]      | [x]      | [x]       |
| /dns/:id                        | [x]     | [x]      | [x]      | [x]       |
| /affiliate                      | [x]     |          |          | [x]       |
| /affiliate/banners              | [x]     | [x]      | [x]      | [x]       |
| /affiliate/banners/:id          | [x]     |          |          | [x]       |
| /affiliate/faq                  | [x]     |          |          | [x]       |
| /affiliate/status_legend        | [x]     |          |          | [x]       |
| /affiliate/tos                  | [x]     |          |          | [x]       |
| /affiliate/landing_pg           | [x]     | [x]      | [x]      | [x]       |
| /affiliate/sales_report         | [x]     | [x]      | [x]      | [x]       |
| /affiliate/payment_setup        | [x]     | [x]      | [x]      | [x]       |
| /affiliate/rich_report          | [x]     | [x]      | [x]      | [x]       |
| /affiliate/sales_graph          | [x]     | [x]      | [x]      | [x]       |
| /affiliate/traffic_graph        | [x]     | [x]      | [x]      | [x]       |
| /affiliate/web_traffic          | [x]     | [x]      | [x]      | [x]       |
| /backups                        | [x]     | [x]      | [x]      | [x]       |
| /backups/:id                    | [x]     | [x]      | [x]      | [x]       |
| /backups/:id/cancel             | [x]     | [x]      | [x]      | [x]       |
| /backups/:id/invoices           | [x]     | [x]      | [x]      | [x]       |
| /backups/:id/welcome_email      | [x]     | [x]      | [x]      | [x]       |
| /backups/order                  | [x]     | [x]      | [x]      | [x]       |
| /domains                        | [x]     | [x]      | [x]      | [x]       |
| /domains/:id                    | [x]     | [x]      | [x]      | [x]       |
| /domains/:id/cancel             | [x]     | [x]      | [x]      | [x]       |
| /domains/:id/nameservers        | [x]     | [x]      | [x]      | [x]       |
| /domains/:id/contact            | [x]     | [x]      | [x]      | [x]       |
| /domains/:id/invoices           | [x]     | [x]      | [x]      | [x]       |
| /domains/:id/welcome_email      | [x]     | [x]      | [x]      | [x]       |
| /domains/:id/dnssec             | [x]     | [x]      | [x]      | [x]       |
| /domains/:id/renew              | [x]     | [x]      | [x]      | [x]       |
| /domains/:id/transfer           | [x]     | [x]      | [x]      | [x]       |
| /domains/:id/whois              | [x]     | [x]      | [x]      | [x]       |
| /domains/order                  | [x]     | [x]      | [x]      | [x]       |
| /floating_ips                   | [x]     | [x]      | [x]      | [x]       |
| /floating_ips/:id               | [x]     | [x]      | [x]      | [x]       |
| /floating_ips/:id/change_ip     | [x]     | [x]      | [x]      | [x]       |
| /floating_ips/:id/cancel        | [x]     | [x]      | [x]      | [x]       |
| /floating_ips/:id/invoices      | [x]     | [x]      | [x]      | [x]       |
| /floating_ips/order             | [x]     | [x]      | [x]      | [x]       |
| /floating_ips/:id/welcome_email | [x]     | [x]      | [x]      | [x]       |
| /licenses                       | [x]     | [x]      | [x]      | [x]       |
| /licenses/:id                   | [x]     | [x]      | [x]      | [x]       |
| /licenses/:id/cancel            | [x]     | [x]      | [x]      | [x]       |
| /licenses/:id/invoices          | [x]     | [x]      | [x]      | [x]       |
| /licenses/:id/change_ip         | [X]     | [X]      | [X]      | [X]       |
| /licenses/:id/welcome_email     | [x]     | [x]      | [x]      | [x]       |
| /licenses/order                 | [x]     | [x]      | [x]      | [x]       |
| /mail                           | [x]     | [x]      | [x]      | [x]       |
| /mail/:id                       | [x]     | [x]      | [x]      | [x]       |
| /mail/:id/alerts                | [x]     | [x]      | [x]      | [x]       |
| /mail/:id/cancel                | [x]     | [x]      | [x]      | [x]       |
| /mail/order                     | [x]     | [x]      | [x]      | [x]       |
| /mail/:id/invoices              | [x]     | [x]      | [x]      | [x]       |
| /mail/:id/log                   | [x]     | [x]      | [x]      | [x]       |
| /mail/:id/stats                 | [x]     | [x]      | [x]      | [x]       |
| /mail/:id/delist                | [x]     | [x]      | [x]      | [x]       |
| /mail/:id/deliverability        | [x]     | [x]      | [x]      | [x]       |
| /mail/:id/reset_password        | [x]     | [x]      | [x]      | [x]       |
| /mail/:id/welcome_email         | [x]     | [x]      | [x]      | [x]       |
| /mail/:id/deny_rules            | [x]     | [x]      | [x]      | [x]       |
| /qs                             | [x]     | [x]      | [x]      | [x]       |
| /qs/:id                         | [x]     | [x]      | [x]      | [x]       |
| /qs/order                       | [x]     | [x]      | [x]      | [x]       |
| /qs/:id/cancel                  | [x]     | [x]      | [x]      | [x]       |
| /qs/:id/invoices                | [x]     | [x]      | [x]      | [x]       |
| /qs/:id/welcome_email           | [x]     | [x]      | [x]      | [x]       |
| /qs/:id/backup                  | [x]     | [x]      | [x]      | [x]       |
| /qs/:id/backups                 | [x]     | [x]      | [x]      | [x]       |
| /qs/:id/change_timezone         | [x]     | [x]      | [x]      | [x]       |
| /qs/:id/eject_cd                | [x]     | [x]      | [x]      | [x]       |
| /qs/:id/insert_cd               | [x]     | [x]      | [x]      | [x]       |
| /qs/:id/reinstall_os            | [x]     | [x]      | [x]      | [x]       |
| /qs/:id/reset_password          | [x]     | [x]      | [x]      | [x]       |
| /qs/:id/restore                 | [x]     | [x]      | [x]      | [x]       |
| /qs/:id/restart                 | [x]     | [x]      | [x]      | [x]       |
| /qs/:id/reverse_dns             | [x]     | [x]      | [x]      | [x]       |
| /qs/:id/setup_vnc               | [x]     | [x]      | [x]      | [x]       |
| /qs/:id/traffic_usage           | [x]     | [x]      | [x]      | [x]       |
| /qs/:id/start                   | [x]     | [x]      | [x]      | [x]       |
| /qs/:id/stop                    | [x]     | [x]      | [x]      | [x]       |
| /qs/:id/view_desktop            | [x]     | [x]      | [x]      | [x]       |
| /servers                        | [x]     | [x]      | [x]      | [x]       |
| /servers/:id                    | [x]     | [x]      | [x]      | [x]       |
| /servers/:id/cancel             | [x]     | [x]      | [x]      | [x]       |
| /servers/:id/invoices           | [x]     | [x]      | [x]      | [x]       |
| /servers/:id/reverse_dns        | [x]     | [x]      | [x]      | [x]       |
| /servers/:id/welcome_email      | [x]     | [x]      | [x]      | [x]       |
| /servers/:id/bandwidth_graph    | [x]     | [x]      | [x]      | [x]       |
| /servers/order                  | [x]     | [x]      | [x]      | [x]       |
| /servers/dedicated              | [x]     | [x]      | [x]      | [x]       |
| /servers/:id/ipmi_live          | [x]     | [x]      | [x]      | [x]       |
| /ssl/:id/cancel                 | [x]     | [x]      | [x]      | [x]       |
| /ssl/:id/invoices               | [x]     | [x]      | [x]      | [x]       |
| /ssl/:id/welcome_email          | [x]     | [x]      | [x]      | [x]       |
| /vps                            | [x]     | [x]      | [x]      | [x]       |
| /vps/:id                        | [x]     | [x]      | [x]      | [x]       |
| /vps/:id/change_root_password   | [x]     | [x]      | [x]      | [x]       |
| /vps/:id/reset_password         | [x]     | [x]      | [x]      | [x]       |
| /vps/:id/block_smtp             | [x]     | [x]      | [x]      | [x]       |
| /vps/:id/cancel                 | [x]     | [x]      | [x]      | [x]       |
| /vps/:id/change_timezone        | [x]     | [x]      | [x]      | [x]       |
| /vps/:id/disable_cd             | [x]     | [x]      | [x]      | [x]       |
| /vps/:id/disable_quota          | [x]     | [x]      | [x]      | [x]       |
| /vps/:id/eject_cd               | [x]     | [x]      | [x]      | [x]       |
| /vps/:id/enable_quota           | [x]     | [x]      | [x]      | [x]       |
| /vps/:id/invoices               | [x]     | [x]      | [x]      | [x]       |
| /vps/:id/insert_cd              | [x]     | [x]      | [x]      | [x]       |
| /vps/:id/restart                | [x]     | [x]      | [x]      | [x]       |
| /vps/:id/reinstall_os           | [x]     | [x]      | [x]      | [x]       |
| /vps/:id/reverse_dns            | [x]     | [x]      | [x]      | [x]       |
| /vps/:id/restore                | [x]     | [x]      | [x]      | [x]       |
| /vps/:id/setup_vnc              | [x]     | [x]      | [x]      | [x]       |
| /vps/:id/start                  | [x]     | [x]      | [x]      | [x]       |
| /vps/:id/change_webuzo_password | [x]     | [x]      | [x]      | [x]       |
| /vps/:id/buy_hd_space           | [x]     | [x]      | [x]      | [x]       |
| /vps/:id/traffic_usage          | [x]     | [x]      | [x]      | [x]       |
| /vps/:id/slices                 | [x]     | [x]      | [x]      | [x]       |
| /vps/:id/buy_ip                 | [x]     | [x]      | [x]      | [x]       |
| /vps/:id/stop                   | [x]     | [x]      | [x]      | [x]       |
| /vps/:id/view_desktop           | [x]     | [x]      | [x]      | [x]       |
| /vps/:id/welcome_email          | [x]     | [x]      | [x]      | [x]       |
| /vps/:id/backup                 | [x]     | [x]      | [x]      | [x]       |
| /vps/:id/backups                | [x]     | [x]      | [x]      | [x]       |
| /vps/:id/change_hostname        | [x]     | [x]      | [x]      | [x]       |
| /vps/order                      | [x]     | [x]      | [x]      | [x]       |
| /websites                       | [x]     | [x]      | [x]      | [x]       |
| /websites/order                 | [x]     | [x]      | [x]      | [x]       |
| /websites/:id                   | [x]     | [x]      | [x]      | [x]       |
| /websites/:id/cancel            | [x]     | [x]      | [x]      | [x]       |
| /websites/:id/invoices          | [x]     | [x]      | [x]      | [x]       |
| /websites/:id/download_backups  | [x]     | [x]      | [x]      | [x]       |
| /websites/:id/login             | [x]     | [x]      | [x]      | [x]       |
| /websites/:id/migration         | [x]     | [x]      | [x]      | [x]       |
| /websites/:id/welcome_email     | [x]     | [x]      | [x]      | [x]       |
| /websites/:id/buy_ip            | [x]     | [x]      | [x]      | [x]       |
| /websites/:id/reverse_dns       | [x]     | [x]      | [x]      | [x]       |
