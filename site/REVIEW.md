# Pre-publish self-review gate — passed Dec 12, 2026 ~1:39 AM ET

Accuracy: every price/limit traced to the vendor's official pricing page fetched Dec 12, 2026 (kit.com/pricing, mailerlite.com/pricing, brevo.com/pricing, beehiiv.com/pricing, getresponse.com/pricing, aweber.com/pricing.htm, moosend.com/pricing). Where a paid price could not be read (Kit, Moosend) the page says "see official pricing" instead of guessing.
Fixes made before publish: removed an unverified Brevo footer-removal claim (replaced with verified billing methods); softened "free plan limited by sends" for Brevo; removed an unverified "GetResponse landing pages" claim.
Links: 14 outbound links checked — 13 returned HTTP 200; kit.com homepage returns 403 to non-browser clients (pricing page 200), assumed bot-blocking, recheck in a browser.
Structured data: 3 JSON-LD blocks (WebPage, ItemList, FAQPage) parse.
Buyer experience: disclosure above the fold, quick picks, one table with source links, per-tool cards, 30-second chooser, FAQ, method note ("not tested hands-on"); mobile table scrolls horizontally; no reviews/ratings invented.
Post-deploy: /, /disclosure.html, /robots.txt, /sitemap.xml, IndexNow key file → 200; unknown path → 404.


## Moosend affiliate link update — Dec 12, 2026, ~2:25 AM ET
- Change: added the approved Moosend referral link (https://trymoo.moosend.com/bl9omheijnct) to data/affiliate-links.json. The build now points the Moosend name link in the comparison table and the "Visit Moosend" button to it, both with rel="sponsored nofollow noopener". The other tools' links are unchanged and still go to the vendor homepages.
- Disclosure: the top-of-page note now says the Moosend links are affiliate links. A short "Affiliate link" label sits under the Moosend card's buttons. The disclosure page names Moosend as the current affiliate program. This meets the FTC requirement for a clear disclosure near the links.
- Honesty check: data/offers.json is unchanged. The tool order is unchanged (Kit, MailerLite, Brevo, beehiiv, GetResponse, AWeber, Moosend), and Moosend is still not in the quick picks. No ratings, reviews or new claims were added. Text diff of the page shows only the disclosure wording and the new label changed.
- Deploy: production deployment dpl_2Uu61QUpDcdQ2da8BWAmdHwws9cc on project adl-emailpicks. One earlier attempt (dpl_CuUSHp94yxNJhBJVJ4ebYW8AuF4P) uploaded files under src/src/, which made the live site return 404 for a few minutes (about 2:24–2:25 AM ET). The corrected deployment fixed it.
- Live check: /, /disclosure.html, /privacy.html, /robots.txt, /sitemap.xml, /style.css and the IndexNow key file all return 200, and an unknown path returns 404. The live index.html sha1 matches the local build. Both Moosend links on the live page point to the referral URL with rel="sponsored nofollow noopener".
- IndexNow: the folder has no IndexNow script (only indexnow_payload.json), so it was not pinged again.
- Affiliate status: Moosend approved, link added. Kit declined at 2:11 AM ET (site too new/thin; can reapply later). GetResponse pending.
