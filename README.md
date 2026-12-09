# SeawolfStore

A campus-only marketplace where every buyer and seller is a verified Stony Brook student. SeawolfStore was our team's final project for CSE 300 at Stony Brook University: a proposal for a safer, simpler way for students to buy and sell dorm goods, plus an interactive prototype of the platform.

**Live site:** https://rakritarao.github.io/seawolfstore/

![Browsing listings on SeawolfStore](docs/browse.png)

## The problem

Students buy and sell mini fridges, textbooks, desks and bikes at every move-in and move-out. Those deals are scattered across group chats and open marketplaces where anyone can post, so scams, fake listings and no-shows are common.

## The idea

One platform only for Stony Brook students:

1. **Browse.** Anyone can look at listings, with store prices shown for comparison.
2. **Verify.** Only students with a Stony Brook NetID can buy or sell (NetID single sign-on with Duo).
3. **Meet.** Buyers reserve an item, meet at a public campus spot and inspect it before confirming the handoff.
4. **Moderate.** Suspicious listings are flagged automatically or reported by students, then held until a moderator reviews them.

## What the prototype does

- Marketplace browsing with search, categories, price, condition and meetup-spot filters
- Item pages with seller verification, saving items and messaging a seller
- A reservation flow: reserve, meet and inspect, confirm the handoff, rate the seller
- Selling with an automatic listing check that flags payment-scam wording, outside links or phone numbers, and prices far below the store price
- A moderation queue for approving or removing flagged listings
- Light and dark mode
- An "About the project" case study with an interactive two-year funding model

It is a front-end prototype. Sign-in is simulated and never asks for a password, payments are not processed, and data is saved only in the visitor's browser.

## My role: funding lead

I owned the funding section of the proposal: what SeawolfStore costs to launch, where the money comes from, and how the platform pays its own running costs.

- Built a **$2,000 launch budget**: $1,575 in one-time costs, $114 in yearly fees paid up front and three months of bills at $70 a month, using current published prices where they exist.
- Planned the funding sources: **$1,200** requested from USG or Campus Residences and **$800** from a 30 to 45 day crowdfunding campaign.
- Designed the revenue model, a **5% checkout fee** paid by sellers, and found the **breakeven: 64 card sales a month** (about two a day) to cover $954 a year in running costs.
- Built a **two-year forecast**: Year 1 ends with $96 in cash after one-time costs, and Year 2 adds $296.
- Named the assumptions to test in a student survey: a $25 average sale, half of sales paid by card, and 1,000 Year 1 sales.

The funding calculator on the site lets you change these assumptions and watch the forecast and breakeven update.

![The case study page](docs/project.png)

## Team

| Member | Section |
| --- | --- |
| Diego Cabiya | Introduction, legal and safety |
| Simon Huang | Audience |
| Rakrita Rao | Funding |
| Mohamed Mohamed | Marketing |
| Jiale Zheng | Technical |
| Daniel Akilov | Competition |

## How it's built

A single static page in plain HTML, CSS and JavaScript, with no framework or build step, hosted on GitHub Pages. The prototype was built with the help of Claude, an AI assistant, from our team's proposal slides. The proposed production stack is Vercel for hosting, Supabase for accounts, listings and photos, and Stripe for card checkout.

To run it locally, open `index.html` in a browser.

## Disclaimer

SeawolfStore is a student concept, not an official Stony Brook University service.
