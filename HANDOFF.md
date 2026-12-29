# How the Deco Studio website is set up

decostudiosd.com is a single-page static website. Deco Studio owns the domain and email; Max hosts the site and makes changes.

## Who owns what

| Piece | Where it lives | Owner |
|---|---|---|
| Domain (decostudiosd.com) | GoDaddy | Deco Studio |
| Email (Microsoft 365) | GoDaddy | Deco Studio |
| Website files | GitHub: `mjjones4254/deco-studio-website` (private) | Max (can be transferred to Deco Studio at any time) |
| Hosting | Vercel, on Max's Pro team | Max |

Every change saved to the GitHub repository goes live on decostudiosd.com in about a minute.

## How the domain points to the site

The domain's DNS stays at GoDaddy. Only two records point to Vercel:

| Type | Name | Value |
|---|---|---|
| A | `@` | the A record value shown in Vercel → Project → Settings → Domains |
| CNAME | `www` | the CNAME value shown on the same page |

Every other record, including the MX, TXT and autodiscover records for Microsoft 365 email, stays exactly as it is. Don't change the nameservers.

## How changes get made

**Day to day, Max makes the changes.** Send him what you want, such as new photos, wording or a new service. He edits the site with Claude, and it goes live by itself.

**If a change breaks something:** in Vercel, open the project's **Deployments** list, find the last good version and choose **Promote to Production**. The site goes back right away.

## Contact form

Inquiries are sent through Web3Forms straight to david@decostudiosd.com, with the visitor's email set as reply-to. The Web3Forms account is under david@decostudiosd.com (sign in with a code emailed there; no password). The free plan covers 250 submissions a month and doesn't accept attachments, so the form asks people to email plans or photos to david@decostudiosd.com.

## Moving the hosting later

If the site ever needs to leave Max's Vercel, Max transfers the GitHub repository to Deco Studio, which connects it to its own hosting (Vercel Pro, or free Cloudflare Pages or Netlify) and repoints the two DNS records above. Cloudflare also requires moving the domain's nameservers; copy every email record first.

## GoDaddy subscriptions

| Subscription | What to do |
|---|---|
| Microsoft 365 Email | Keep |
| DECOSTUDIOSD.COM | Keep, on auto-renew |
| Basic Managed Hosting for WordPress | Not needed once the new site is live. Already set to cancel; ask GoDaddy about a refund for unused time if wanted |
| Standard SSL | Not needed (Vercel includes https). Turn off auto-renew |

## After launch

1. Add the site to Google Search Console and submit `https://decostudiosd.com/sitemap.xml`.
2. Make sure the Google Business Profile links to the new site.
3. If the old site had pages people linked to (such as `/about` or `/contact`), add redirects for them in `vercel.json`.

## Check before launch

- [ ] The studio lead's name (the site says David Reyes) and his BFA from Universidad de Guadalajara
- [ ] AGC membership is current
- [ ] License number CSLB #1101656
- [ ] The process video: the current one appears to be stock footage. Swap in his own video if he has one (`img/studio.mp4`).
- [ ] Photos for services that don't have any yet: kitchen vent hoods, clothing stores, breweries, furniture, plaster pots
- [ ] FAQ answers read right to him
- [ ] Every phone number and email address is correct
