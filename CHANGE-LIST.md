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
| C16 | Optimization baseline: kul size, bari files, page weight, load time, Lighthouse naap | Done, baseline docs/measure-v4-baseline.json aur lighthouse-v4-baseline.json, home initial 6,820,844 bytes, full 13,998,384, Lighthouse performance 63 local, kul repo 54,972,247 bytes |
| C17 | Images resize cap 1920 width ratio exact crop nahi, WebP quality 82, jo encode asal se bara woh reject asal rakho, references sweep | Done, 193 images WebP (162 pehli koshish, 27 doosri quality par, 4 map lossless), 50,561,213 se takreeban 8.1 MB, references 889 update, favicon png quantize 28,996 se 5,468, SSIM bari files 0.94-0.97, unused rukn-share.jpg hataya |
| C18 | Logo WebP, favicon halka, hero/logo eager fetchpriority, below fold lazy waisa hi | Done, logo webp 166,849 se 16,372, header/footer logo eager fetchpriority 20 jagah, home hero banner eager aur preload, baaki lazy waisay hi |
| C19 | CSS/JS minify logic same, fonts TTF se WOFF2, ghair istemal font faces hatao | Done, CSS 231,445 se 187,749 minify, JS terser chhota farq kyunke pehle se minified tha, 7 TTF 997,252 se WOFF2 352,896 |
| C20 | Local test 10/10 zero 404/JS/external, overflow 320/360/393/768/1024 zero, tooti tasaveer 0, screenshot diff v4 se, animation same | Done, local 10/10 zero 404/JS/external, overflow 320/360/393/768/1024 par 0, tooti tasaveer 0, screenshot diff v4 se har width 1 percent se kam pixels, home initial 6,820,844 se 2,119,000 takreeban, full 13,998,384 se 2,971,000 takreeban, Lighthouse local 63 se 65-73 |
| C21 | Stamp ?v=5 unified purana ?v=4 zero, merge main push, live verify 10 pages 200, live load aur Lighthouse dobara | Done, stamp ?v=5 kul 821 jagah purana ?v=4 zero, merge main push ho gaya, live 10/10 pages HTTP 200 curl se, live Lighthouse browser tunnel band honay se nahi chala Partly note, local Lighthouse 63 se 65-73 |
Scope lock C16-C21: assets images/fonts/css/js, HTML asset references aur loading attributes, CHANGE-LIST.md, SITE-CONTEXT.md. Design, layout, animation, branding, text, 49 excluded pages, forms nahi badlenge. Saboot: baseline aur after screenshots 320/393/768/1024/1280, size gintee pehle baad, SSIM bari files, local test, live HTTP 200.
| C22 | Menu khula heading clip: 320/360/393/768 par hamburger menu khulne par hero heading oopar wala hissa overlap/clip, panel cream background hero jaisa aur heading ke beech khatam. Fix: 991px tak menu panel solid safed card, kinara, saaya, margin, taake heading se alag saaf nazar aaye, band karne par sab waisa hi, 1024 na chhedo | Done, panel safed card poori screen ooncha 991px tak, heading poori dhaki, menu khula/band screenshots 320/360/393/768, reviewer 5/5 PASS |
| C23 | 320 header tagline: GLOBAL TRADE & BUSINESS SERVICES 7.52px parhi nahi jati, wajah max-width 1199 rule baad mein aakar 479 rule ko daba deta hai. Fix: 479px tak sirf header tagline parhne ke qabil size, logo/naam kata na ho, side scroll na aaye | Done, tagline 7.52px se 9.6px 479px tak sirf header, logo 38px, naam kata nahi, overflow 0, reviewer 5/5 PASS |
Scope lock C22-C23: sirf assets/css/rukn.shared.css ke aakhir mein scoped rules (991px tak menu panel, 479px tak header brand), CHANGE-LIST.md, SITE-CONTEXT.md, aur stamp ?v=6 ke liye saari HTML asset references. Design, animation, branding, text, tasaveer, 1024 desktop, 49 excluded pages nahi badlenge, site ?v=5 se bhari nahi hogi. Saboot: baseline screenshots reference/v6-baseline, after menu khula/band screenshots har mobile width, local 10/10 zero 404/JS error, overflow 320/360/393/768/1024 par 0, size naap, live 10 pages HTTP 200.
