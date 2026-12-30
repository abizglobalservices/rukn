# CHANGE-LIST, Igrant extract publish (repo: rukn)

Date: 2026-12-30. Reference: https://igrant.webflow.io/home-pages/home-v1
Scope lock: sirf 10 main pages (home, about-us, services, visa, countries, contact-us, team, coaching, blog, career). Baaki 49 linked pages Sardar ke faislay par exclude, un ke links 404 denge. Branding Igrant jaisi hi, rebrand hukm nahi aaya.

| Item | Kaam | Haal |
|---|---|---|
| C01 | Recon aur extract 10 pages, 270 files, relative paths, ?v=1 stamp | Done |
| C02 | Forms 11 submission band, template bar/badge removals | Done |
| C03 | Local test /rukn/ subpath, zero 404, zero JS error | Done |
| C04 | Repo rukn public, main/root GitHub Pages live ?v=1 | Done |
| C05 | Change Control jaali 8 files | Partly, workflow file credential workflow scope ki wajah se push nahi hui, 7/8 files live hain |
| C06 | Animation audit reference vs live | Done, koi missing ya broken animation nahi mili |
| C07 | Animation port | Done, port ki zaroorat nahi pari, code change nahi, stamp ?v=1 hi raha |
| C08 | Screenshot match | Partly, reference ki lazy tasaveer headless check mein load nahi hotin, live par load hoti hain |
| C09 | 49 linked pages | Not done, Sardar ka faisla sirf 10 pages publish karo |
| C10 | 2026-12-31 fix: home About heading/button par banner photo overlap, 992-1199px scoped CSS padding-left 2.5rem sirf .section.about-v1 .about-title-wrapper, stamp ?v=2 | Done, local aur live test report mein |

Licence note: paid Webflow template ho sakti hai, live istemal se pehle licence Sardar ko confirm karni hai. Demo figures asal proof nahi.
| C11 | Rebrand Rukn Partners Shpk: asal logo YouTube profile se, naam/titles 10 pages, rang navy/gold/green/cream, phone +355 68 219 8688, email ruknpartners@gmail.com, address Rruga Gjon Buzuku Tirana, asal social FB/IG/YT, WhatsApp, Webflow credit hata, stamp ?v=3 | Done, reviewer 6/6 Pass, local test 10/10 zero 404/JS/external, overflow 50/50 zero |
| C12 | 1024 About entry-state overlap: 992-1199px heading wrapper position relative z-index 5, entry aur end dono states overlap 0 naap ke saath | Done, reviewer 6/6 Pass, local test 10/10 zero 404/JS/external, overflow 50/50 zero |
| C13 | Footer logo block: RUKN PARTNERS SHPK naam har width 320/360/393/768/1024 par saaray 10 pages mein poora saaf nazar aaye, tagline GLOBAL TRADE & BUSINESS SERVICES kate baghair, header logo na chhedo | Done, wajah naam cream rang cream background par tha aur column tang tha, footer naam navy aur lockup wrap, har width screenshot saboot |
| C14 | 1024 header Pages dropdown click/hover par khule, pehle local aur live wajah verify, asal kharabi ho to fix, sirf preview tool masla ho to saboot | Done, hover khulta tha click band kar deta tha, ab hover aur click dono par list khuli, live file local se md5 barabar thi |
| C15 | 1024 About entry par ABOUT US label poora saaf nazar aaye, heading harf aur animation waisay hi | Done, label ko cream background 992-1199px scoped, screenshot saboot |
Scope lock C13-C15: sirf assets/css/rukn.shared.css (footer brand lockup, dropdown, about label scoped rules), CHANGE-LIST.md, SITE-CONTEXT.md, aur stamp ?v=4 ke liye saari HTML asset references. Branding, animation, layout, 49 excluded pages nahi badlenge. Saboot: baseline aur after screenshots 320/393/768/1024/1280, footer naam har width screenshot, local 10/10 zero 404/JS error, overflow 320/360/393/768/1024 par 0, live 10 pages HTTP 200.
