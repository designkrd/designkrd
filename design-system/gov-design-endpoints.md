# gov.design: subdomains and endpoints (2026-12-20)

Method: passive only. Sources are the sites' own HTML, links and JavaScript bundles, plus live status checks of paths those files reference. No subdomain brute-forcing and no scanning.

## 1. Subdomains

| Host | Status | Notes |
| --- | --- | --- |
| `gov.design` | live (HTTP) | Landing page (React) plus the old 2015–2016 Jekyll blog under `/blog/` |
| `standart.gov.design` | live (HTTP) | The standard v2.0 (Angular single-page app) |
| `docs.gov.design` | redirects to `lab.ag` | Parked domain, not a real docs site |

- The only subdomain linked from the project's own pages is `standart.gov.design`.
- Certificate-transparency lookup (crt.sh) for `%.gov.design` returned zero certificates, so there is no public certificate list to mine. Both sites are served over plain HTTP.
- `*.gov.design` has wildcard DNS: any made-up name resolves. So a name "resolving" does not mean a site exists. I did not guess names, and I can't produce a trustworthy full subdomain list from public sources.
- Related names, not subdomains: `design.gov.ru`, `beta.gov.ru`, `promo.gov.ru` (the project's earlier domains; unreachable or unconfirmed from here).

## 2. gov.design endpoints

### Pages
| Path | Status |
| --- | --- |
| `/` | 200 landing page (React, bundle `/static/js/main.c633fe1b.js`) |
| `/blog/` | 200 blog index |
| `/blog/2015/11/25/hello_world.html` | 200 |
| `/blog/2015/12/08/letstimebegin.html` | 200 |
| `/blog/2015/12/11/map.html` | 200 |
| `/blog/2015/12/23/userpic.html` | 200 |
| `/blog/2016/01/21/underline.html` | 200 |
| `/blog/2016/01/22/beopen.html` | 200 |
| `/blog/2016/02/12/weare.html` | 200 |
| `/blog/2016/04/04/interface.html` | 200 |
| `/blog/2016/06/16/license.html` | 200 |
| `/blog/2016/11/08/accessibility.html` | 200 |

### Not found (404)
`/about/`, `/news`, `/news/`, `/news/4`, `/news/5`, `/news/6`, `/design`, `/design-system/`, `/grid`, `/storybook`, `/test`, `/robots.txt`, `/sitemap.xml`, `/feed.xml`, `/blog/feed.xml`, `/blog/sitemap.xml`, `/CNAME`.
`/news/4`, `/news/5` and `/news/6` appear in the landing bundle but return 404 now. The `/design`, `/grid`, `/storybook` and `/test` strings in the bundle are not live routes.

### Assets (200)
- `/static/js/main.c633fe1b.js`
- `/images/main/white-eagle.svg`, `/images/main/how-to-use.svg`, `/images/main/system-7.png`
- `/images/layout/eagle_hires.png` (other `/images/layout/*` names exist in the bundle: eagle_lowres.png, layout_sample, layout_sample_top, Micromodul_grid, string_length and similar; extensions not checked)
- `/video/gov_sound_2.mp4`
- `/assets/media/userpic/profile_pic_guide.png` (also `.sketch` and `.psd`, linked from the blog)
- Referenced but not checked: `/images/landing/newsCart_1.png` to `newsCart_3.png`, `/images/news/755138734584473.jpg`, `/images/news/_AMA1546.jpg`, `/images/news/20170119_gaf_u39_046.jpg`, `/images/svg/social/{fb,twitter,vk}.svg`, `/images/svg/typography/close.svg`, `/images/png/colors/color2.png`.

## 3. standart.gov.design endpoints

Angular single-page app. **Every path returns 200 with the same shell** (even `/robots.txt`, `/sitemap.xml`, `/api`, `/nonexistent-xyz`), so status codes prove nothing here. The routes below are the ones the site links or defines in its bundle (110 links).

### Home
`/`

### design (24)
`/design/accordion`, `/design/back-link`, `/design/buttons`, `/design/checkbox`, `/design/color`, `/design/date-input`, `/design/errors-message`, `/design/errors-summary`, `/design/file-upload`, `/design/go-to-section`, `/design/gos-header`, `/design/layout`, `/design/list`, `/design/list-document`, `/design/list-icon`, `/design/list-person`, `/design/map`, `/design/news-feed`, `/design/news-important`, `/design/radiobutton`, `/design/select`, `/design/site-menu`, `/design/spoiler`, `/design/text-area`, `/design/text-field`, `/design/typography`, `/design/warning`

### analytics (9)
`/analytics/advantages`, `/analytics/anlytics-efficiency`, `/analytics/completion-operations`, `/analytics/cost-estimate`, `/analytics/instruments`, `/analytics/measuring-the-success`, `/analytics/service-performance`, `/analytics/usability`, `/analytics/user-satisfaction`

### research (21)
`/research/analiz-issledovaniy`, `/research/consent`, `/research/contextual-research`, `/research/controversial-moments`, `/research/deep-interview`, `/research/investigate`, `/research/methods`, `/research/moderated-usability-testing`, `/research/participants-with-disabilities`, `/research/planning`, `/research/pop-up`, `/research/remote-research`, `/research/research-fixation`, `/research/research-in-workgroups`, `/research/resume`, `/research/rounds`, `/research/search`, `/research/user-experience`, `/research/user-experience-maps`, `/research/users-needs`, `/research/users-online`, `/research/users-research`
Also linked: `/research/%20places` (a typo in the site's own link, with an encoded space).

### projection (13)
`/projection/appearance`, `/projection/creating-services`, `/projection/forms-works`, `/projection/information-services`, `/projection/interface-text`, `/projection/messages`, `/projection/personal-information`, `/projection/project-service`, `/projection/prototyping`, `/projection/questions`, `/projection/service-name`, `/projection/service-size`, `/projection/use-patterns`

### team (4)
`/team/contractor`, `/team/other-departments`, `/team/several-teams`, `/team/team-management`

### agile (4)
`/agile/introduction`, `/agile/methods`, `/agile/principles`, `/agile/workspace`

### availability (4, linked in the menu, not in the bundle route list)
`/availability/digital-support`, `/availability/evaluate`, `/availability/issledovaniya`, `/availability/trebovaniya`

### editorial (18, linked in the menu)
`/editorial/analyze`, `/editorial/description-of-public-service`, `/editorial/difficulty-levels`, `/editorial/employee-information`, `/editorial/event-report`, `/editorial/hyperlink-rules`, `/editorial/information-authority`, `/editorial/instruction-action-plan`, `/editorial/language-clarity`, `/editorial/link-rules`, `/editorial/news-change-legislation`, `/editorial/news-of-the-change`, `/editorial/relevance-information`, `/editorial/service-communications`, `/editorial/service-style`, `/editorial/subjects`, `/editorial/tasks`, `/editorial/visual-feed-principles`

### government (4, linked in the menu)
`/government/ispolneniye`, `/government/razmeshcheniye-goszakupok`, `/government/teamwork`, `/government/uchastiye`

### Assets
- `/assets/styles/{color,layout,typography}/...` and `/assets/guide-pics_v3/guide-*/...` (design images; saved locally in `images/standart-gov-design/`). A directory URL such as `/assets/styles/color/` returns 403.
- `/favicon.ico` (200)
- Bundles: `runtime.ec2944dd8b20ec099bf3.js`, `polyfills.f6ae3e8b63939c618130.js`, `main.771c78e7134582a1faa0.js`
- No API endpoints found. `/api` is only the SPA shell.

## 4. External endpoints referenced by the project
- GitHub: https://github.com/govdesign
- Telegram: https://t.me/govdesign
- Twitter/X: https://twitter.com/DesignGovRu
- Facebook: https://www.facebook.com/gov.design/
- Vimeo (promo video embed and oEmbed): https://player.vimeo.com/video/ , https://vimeo.com/api/oembed.json
- Google Form (join the project): https://docs.google.com/forms/d/e/1FAIpQLScVWLijJkNFwn7NlCJVwQJJPSK_khTnjAwA0vFMIqqoagHCcQ/viewform
- Short link: https://goo.gl/LrBNgw
- Partners: http://www.aic.ru/ , http://www.lab.ag/ , https://www.rtlabs.ru/
- State portals linked from the landing page: beta.gov.ru, data.gov.ru, open.gov.ru, regulation.gov.ru, government.ru, duma.gov.ru, council.gov.ru, mchs.gov.ru, zakupki.gov.ru, gosuslugi.ru, nalog.ru, roi.ru, culture.ru, pfrf.ru, fss.ru, mil.ru, supcourt.ru, ksrf.ru, minsvyaz.ru, rostelecom.ru, gov.ru
- Analytics and trackers in the bundle: Yandex Metrica (mc.yandex.ru and related), Yandex ad and sync hosts, Beeline sync (fcpe.beeline.ru)

## 5. Limits
- Subdomain list is not exhaustive (wildcard DNS, no certificate data). Only three hosts are confirmed or known.
- Paths from bundles are strings the code mentions, not proof that each is live. Checked ones carry a status.
- Content under `/blog/` pages not listed above was not crawled beyond the blog's own 176-file repo (see `gov-design.md`).
