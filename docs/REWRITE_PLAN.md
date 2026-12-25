# Rewrite plan: item history app

Status: **proposed, not approved.** Nothing in this plan has been built.

## Goal

Record an item and its story as it happens, mostly from an iPhone, so that everything
needed to make a video about it or sell it is in one place.

- **Users:** two people, both on iPhone, plus a desktop browser for research and editing.
- **Must work with no signal:** estate sales, barns and basements.
- **No data to migrate:** the current app was never published.

## Why replace the current app

The Laravel app is a desktop catalog. Its tests pass, but search, barcode scanning and the
dashboard charts do not work in the browser, and it has no offline support. Much of its code
serves needs this project does not have: per-user permissions, a public API, PDF reports.

## How it will work

### On the phone

1. Open the app from the home screen. It opens with or without signal.
2. Tap **Add**, take or choose photos, enter a name, save. Only the name is required.
3. Optionally add the price, the seller and what they said about the item.
4. The item shows **Waiting to upload** until the server confirms it, then **Saved**.

### At the desk

Same app, wider layout: fill in details, add research, organize photos, prepare videos.

### On each item

| Section | Contents |
|---|---|
| Timeline | Dated events with notes, photos, short clips and cost |
| Backstory | Facts about the item, each marked *confirmed*, *told to me* or *a guess*, with its source |
| Money | Paid, spent, estimated value over time, sale price, fees, shipping, profit |
| Video | The story, key facts, best photos and costs on one screen, plus links to published videos |

Event types: acquired, cleaned, repaired, researched, valued, moved, filmed, listed, sold,
loaned, returned, given away, traded, lost, disposed, note.

## Offline design

This is the riskiest part, so it is built and tested first.

- **Saved on the phone first.** Every new item, event and photo is written to the phone's
  storage before any upload is attempted.
- **Uploads need the app open.** iPhones do not let web apps upload in the background. The app
  uploads when it is opened or regains signal, and always shows how many things are waiting.
- **No duplicates.** IDs are created on the phone, so a retried upload cannot create a second copy.
- **Two people editing.** Timeline entries are only ever added, so they cannot collide. If both
  people edit the same field, the later edit wins and the earlier value stays in the change log.
- **Nothing is dropped silently.** A failed upload stays in the queue with its error visible.

**Known limit:** until an item uploads, the phone holds the only copy. Deleting the app from the
home screen would lose it. For anything important, take photos with the normal Camera app and
attach them, so the originals are also in the photo library.

**Fallback:** if stage 1 testing shows a home-screen web app is not reliable enough, the same
server and data can be used by a native iPhone app. That adds an Apple developer account and an
app distribution step, so it is not the starting point.

## Technology

| Part | Choice | Reason |
|---|---|---|
| Language | TypeScript throughout | One language for phone, desktop and server |
| Screens | React and Vite, installed to the home screen | One app for phone and desktop |
| Server | Cloudflare Workers | No server to maintain |
| Database | Cloudflare D1 (SQLite) | Ample for two users; has point-in-time restore |
| Photos and clips | Cloudflare R2, private | No download fees; never publicly readable |
| Sign-in | Passkeys (Face ID) inside the app | Works with offline screens |
| Tests | Vitest and Playwright | Playwright tests the real screens, which the old app lacked |

**Sign-in:** there is no public sign-up. The two accounts are created by a setup command, which can
also issue a one-time link if a phone is lost. Cloudflare Access, a login wall in front of the app,
was considered and rejected: when its session expires it can conflict with offline apps.

**Cost:** free to start. The paid plan is $5/month and extends database restore from 7 to 30 days.
Photo storage is free to 10 GB, then about $0.015 per GB each month. As an example, 500 items with
20 photos of 3 MB each is about 30 GB, or roughly $0.30/month.

## Data

| Table | Purpose |
|---|---|
| `items` | Name, description, category, brand, model, year, condition, dimensions, status, location |
| `events` | The timeline: item, type, date, note, cost, person, who recorded it |
| `facts` | Backstory claims: statement, certainty, source |
| `media` | Photos, clips and documents: item, optional event, caption, order, upload state |
| `sales` | Price, fees, shipping, platform, buyer |
| `loans` | Borrower, date out, date due, date returned |
| `valuations` | Value, source, date |
| `videos` | Title, status, link; one video can cover several items |
| `people`, `locations`, `tags` | Shared lists |
| `changes` | Who changed what, with the previous value |

Rules carried over from the current app:

- Selling, trading, giving away, loaning, losing or disposing of an item sets its status.
- An item that is already gone cannot be sold again without first being returned or corrected.
- Only a loaned item can be returned.
- Every change in estimated value is kept.
- Deleted items go to trash first. Purging one also deletes its files, which the current app does not do.

Money is stored in whole cents.

## Backups

- Database: D1 point-in-time restore.
- Everything: a **Download everything** button that saves the data as CSV and JSON along with all
  original photos, for keeping on a computer. The app reminds you if the last one is over 30 days old.
- Deploys never touch stored photos, because code and photos live in separate services.

## Stages

Each stage ends with something usable. The next starts only after the check passes.

### Stage 1: capture

Sign-in, home-screen install, add an item with photos, timeline, item list, offline saving and upload.

**Check, on both iPhones:**

- [ ] In airplane mode, open the app and add 5 items with 4 photos each.
- [ ] Close the app fully, reopen it still offline, and see all 5.
- [ ] Turn signal back on, open the app, and see all 5 on the desktop with no duplicates.
- [ ] Interrupt an upload halfway and confirm that it resumes.
- [ ] Leave the app unopened for over a week with items waiting, then confirm they are still there.

### Stage 2: find and tell the story

Search, filters, locations, tags, backstory facts, the video page, **Download everything**.

**Check:** prepare one real video using only the app. Restore the downloaded copy into a test setup.

### Stage 3: money

Costs, value history, sales, loans, profit, a simple dashboard.

**Check:** take one item from purchase through repair to sale and confirm the profit by hand.

### Stage 4: extras, chosen after real use

QR labels, barcode scanning, voice notes turned into text, CSV import, drafted video outlines.

## Left out

Per-user permissions, public API, PDF reports, storage of full-length video footage (keep that on a
computer and link the finished video), App Store release.

## What happens to the current code

The Laravel app is tagged so it stays retrievable, then removed when stage 1 is merged. Work stays in
this repository. It is currently public and should be made private before the app goes live.

## Needed from the owner

1. Approval of this plan, or changes to it.
2. A Cloudflare account, before the stage 1 phone check. Building and automated tests do not need it.
3. A web address. A free `workers.dev` one works. Choose before setting up Face ID sign-in, because
   passkeys are tied to the address and must be set up again if it changes.
