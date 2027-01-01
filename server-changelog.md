---
layout: default
title: Server Changelog
---

# Server Changelog

All notable changes to the horizOn Server (Backend API).

[Back to Overview](.)

## 1.91.2 (2027-01-01)


### Bug Fixes

* **users:** name the real 30 character limit when a username is too long

## 1.91.1 (2027-01-01)


### Bug Fixes

* **auth:** accept player emails with up to 254 characters
* **mail:** ask for the SMTP password again when host or username changed
* **news:** ask for the AI key again when the base URL changed

# 1.91.0 (2027-01-01)


### Bug Fixes

* **mail:** close the gaps an independent review found in the player mail limits


### Features

* **mail:** limit player mails through horizon.pm and close the ways to misuse them

# 1.90.0 (2027-01-01)


### Bug Fixes

* **email:** cover the mail server endpoints and limits with tests
* **email:** send account mails from noreply@horizon.pm


### Features

* **smtp:** choose a mail server per project

## 1.89.4 (2026-12-30)


### Bug Fixes

* **cloud-save:** enforce mobile update floors independently of recovery and web

## 1.89.3 (2026-12-30)


### Bug Fixes

* **achievements:** retain Steam API names in compact project catalogs

## 1.89.2 (2026-12-29)


### Bug Fixes

* **auth:** keep approved BodySeasons mobile sessions revocable across inactivity

## 1.89.1 (2026-12-22)


### Bug Fixes

* **cloud-save:** reserve protected capacity only for approved projects

# 1.89.0 (2026-12-22)


### Bug Fixes

* **cloud-save:** bind recovery retries to the intended player


### Features

* **cloud-save:** coordinate device recovery with versioned writes

# 1.88.0 (2026-12-21)


### Bug Fixes

* **leaderboards:** preserve active slot settings when resolving the score mode


### Features

* **leaderboards:** cap continuous validated sums without evicting players


### Performance Improvements

* **leaderboards:** skip existing score lookup on board creation

## 1.87.1 (2026-12-21)


### Bug Fixes

* **leaderboards:** bind protected submissions to start rules and close rejected tickets
* **leaderboards:** retain board bans across concurrent period changes

# 1.87.0 (2026-12-21)


### Features

* **leaderboards:** settle validated sums and protected object changes with period rewards

# 1.86.0 (2026-12-19)


### Bug Fixes

* **email-sending:** limit each player to one email per 24 hours
* HTML-escape email template variables in the body
* isolate cooperative gold deletion cleanup
* **server:** separate full index manifests from tenant bootstrap


### Features

* validate ZomBat cooperative gold settlement

## 1.85.1 (2026-12-14)


### Bug Fixes

* document the Steam friends match response and the Steam API names of achievements in the app OpenAPI

# 1.85.0 (2026-12-13)


### Bug Fixes

* **steam-link:** findings of the external review
* **steam:** call the Steam feature Steam Integration


### Features

* **steam-link:** Steam API name on achievements
* **steam-link:** Steam friend match
* **steam-link:** Steam Link pages in the public sitemap
* **steam-link:** Steam sign-in, sign-up and linking for players
* **steam-link:** Valve client and encrypted Steam config per API key

## 1.84.1 (2026-12-12)


### Bug Fixes

* account settings repository test uses one live setting per type
* carry leaderboard bans to the period that won a roll race
* check the project scope before the admin entry list reads a board
* cover the period archive in the leaderboard lease integration test
* create accounts and account_settings indexes at startup, no ticket collections in account databases
* **db:** create apple id and created_at account indexes at startup
* **email:** text/plain part for account mails and no mail to Apple stand-in addresses
* **leaderboard:** keep a concurrent ban when a score is submitted
* **realtime:** a key or session change committed before the check no longer ends a socket delivered late
* recover leaderboard bans of a pod that died during a roll race
* roll leaderboard periods under the request write lease

# 1.84.0 (2026-12-11)


### Bug Fixes

* **notifications:** exact digest counts and review fixes for account events
* **notifications:** fluid mail layout, wrapped long words, no settings link for plain addresses
* **notifications:** keep each plain-text table row apart from user text
* **notifications:** no default recipient for an Apple private relay login email
* **notifications:** race-safe recipient limits, resend and mail failure, digests for confirmed addresses
* **notifications:** record a new account for admins only after the sign-up committed
* **notifications:** review findings on admin and ticket reply mails
* **notifications:** second review pass on the account events
* **notifications:** send every notification mail with a plain-text part
* **tickets:** guest ticket access and reply with ticket number and email
* **tickets:** keep the guest email out of ticket creation logs
* **tickets:** retire the public ticket lookup by number


### Features

* **groups:** account group ceiling as percent of the user limit
* **notifications:** account events and mail contents for the email notifications
* **notifications:** admin event and ticket reply mails
* **notifications:** email notification core for dashboard accounts
* **notifications:** recipient address with double opt-in and guest ticket path


### Performance Improvements

* **tickets:** index support tickets in the main database
* **tickets:** index ticket messages by ticket id

## 1.83.3 (2026-12-09)


### Bug Fixes

* **auth:** count only created players against the sign-up limit
* **security:** project-scoped account keys manage their whole project

## 1.83.2 (2026-12-09)


### Bug Fixes

* **auth:** cover the auth hardening with tests
* **auth:** harden player auth after the security review of 2026-12-08

## 1.83.1 (2026-12-02)


### Bug Fixes

* **sitemap:** drop the noindex legal pages

# 1.83.0 (2026-11-30)


### Bug Fixes

* **leaderboard:** unit tests for scoring periods and rewards
* **testimonials:** list only approved testimonials publicly


### Features

* **leaderboard:** scoring periods with lazy roll over and claimable rank rewards
* **testimonials:** optional 1 to 5 star rating per testimonial

## 1.82.1 (2026-11-29)


### Bug Fixes

* **leaderboard:** project-scoped account keys can manage the boards of their own project
* **validated-actions:** project-scoped account keys can save and reset their own rules

# 1.82.0 (2026-11-24)


### Bug Fixes

* **items:** unique definitions keep their previous JSON shape
* **items:** unit tests for stack mode lock, grants, equip, discard and stack block


### Features

* **items:** stack templates, stack slots and stack grants behind ITEMS_STACK_ENABLED

# 1.81.0 (2026-11-23)


### Features

* **items:** read and preserve stack inventory schema v2 and stack templates

## 1.80.1 (2026-11-23)


### Bug Fixes

* **user-email:** default verification mail links to the verify endpoint
* **user-email:** player password reset link works, mail language passed on

# 1.80.0 (2026-11-23)


### Features

* **auth:** link a guest account to email, Google or Apple

# 1.79.0 (2026-11-18)


### Features

* **analytics:** attribute developer registration milestones

## 1.78.2 (2026-11-17)


### Bug Fixes

* **api-keys:** list only the assigned project for scoped account keys
* **matches:** retry a result report that loses to a simultaneous one
* **realtime:** probe waits for the socket close before the ticket reconnect

## 1.78.1 (2026-11-16)


### Bug Fixes

* **realtime:** name the source repository on the gateway image so ghcr creates the package

# 1.78.0 (2026-11-16)


### Bug Fixes

* **item-gifts:** cover gift kinds and cleanup dependency in existing inbox and deletion tests
* **realtime:** confirm a missing lease before closing a connection as replaced
* **realtime:** make the probe hold up in fire tests
* **realtime:** replace the benchmark script with an SDK-like probe
* **realtime:** report realtime only where a gateway runs
* **realtime:** resume tickets read the core project key, replay uses the commit time
* **realtime:** run the Mongo stream test on a chat topic
* **users:** manage players whose project key was deleted


### Features

* **account:** conclude the data processing agreement online
* **api-keys:** restore deleted project keys with their players and data
* **item-gifts:** send items privately through the inbox with decline and safe returns
* **realtime:** bind gateway calls to the authenticated project and carry limits in the ticket
* **realtime:** gateway image in CI and socket v2 probe
* **realtime:** one shared stream per gateway pod, socket sends, resume tickets and drain
* **realtime:** probe socket base for the Develop gateway port
* **realtime:** publish realtime connection limit and burst per tier
* **realtime:** push chat messages and match state with the event
* **realtime:** socket frames, resume tickets, snapshots and burst limits in the backend


### Performance Improvements

* **realtime:** fewer writes per chat send and match turn

# 1.77.0 (2026-11-15)


### Features

* **matches:** limit open matches per account

# 1.76.0 (2026-11-12)


### Features

* **auth:** block fulldiets.com and further disposable email domains

## 1.75.12 (2026-11-10)


### Bug Fixes

* **news:** send LLM translations through the server with the stored key

## 1.75.11 (2026-11-06)


### Bug Fixes

* **api-keys:** regenerate swaps the secret in place and keeps all project data
* **api-keys:** stub the player binding in api key test mocks

## 1.75.10 (2026-11-05)


### Bug Fixes

* **cloud-save:** filter admin cloud save list by player ID

## 1.75.9 (2026-11-03)


### Bug Fixes

* **loadtest:** draw the report charts once in headless Chrome so the HTML needs no JavaScript
* **loadtest:** run a stage from several load clients and cut the window at the hold end
* **seo:** list all feature pages and the legal pages in the sitemap
* **sitemap:** omit lastmod for static pages

## 1.75.8 (2026-10-30)


### Bug Fixes

* **docker:** check the AOT cache for code regions instead of a JDK 25.0.4 log line

## 1.75.7 (2026-10-30)


### Bug Fixes

* **lease:** release background write leases before the MongoDB client closes
* **mongo:** keep one MongoConfig constructor so the configuration proxy can be built
* **user-limit:** send each user limit warning mail once per limit


### Performance Improvements

* **cloudsave:** skip the player read when the session verified the player
* **mongo:** make driver wire compression configurable per deployment
* **news:** cache the app news list per pod for 30 seconds
* **signals:** skip key hashing for players already counted today on this pod
* **tasks:** take the write lease only for accounts with work in minute sweeps
* **users:** drop the token existence check on anonymous signup

## 1.75.6 (2026-10-28)


### Bug Fixes

* **mongo:** read the index list and the evidence slot from the primary
* **mongo:** run a read transaction again after an election interrupts it
* **security:** let a forwarded failure keep its status


### Performance Improvements

* let the primary alone acknowledge writes nobody misses after a failover
* **mongo:** create account indexes per collection in one command, side by side
* **mongo:** read-only tenant transactions commit on the primary alone
* **mongo:** request write lease acknowledged by the primary alone
* **mongo:** skip unchanged index definitions after a pod start
* take the restore write lease only before the first tenant write
* **user-management:** group writes into one transaction only next to the primary
* **user-management:** one majority wait for sign-up with session, password reset and sign-out everywhere
* **validated-actions:** drop two majority waits from score writes and context release

## 1.75.5 (2026-10-26)


### Performance Improvements

* cut Mongo and backend CPU per app request

## 1.75.4 (2026-10-26)


### Bug Fixes

* **docker:** keep machine code out of the AOT cache

## 1.75.3 (2026-10-26)


### Bug Fixes

* **core:** convert raw Mongo date filters with the template converter
* **core:** keep Mongo reads out of monitors on request paths
* **statistics:** read cached catalogs outside the cache lock


### Performance Improvements

* **docker:** train a JDK 25 AOT cache so the image ships with it

## 1.75.2 (2026-10-26)


### Bug Fixes

* **core:** read cached account routes outside the cache lock

## 1.75.1 (2026-10-26)


### Bug Fixes

* **cache:** format hit rates in the cache statistics log
* **loadtest:** add production capacity simulation and analysis
* **loadtest:** name test players and make the leaderboard steps optional
* **loadtest:** sample sign-ins under the server cap and add the HTML report
* **usermanagement:** raise the default guest sign-in limit to 120 per IP and project


### Performance Improvements

* **core:** share request write leases per account and pod in 1 s windows

# 1.75.0 (2026-10-25)


### Features

* **project-migration:** export one project's content for the Simple Server

## 1.74.2 (2026-10-25)


### Bug Fixes

* **auth:** mark check-auth responses no-store so shared caches never reuse them
* **chat:** report the Free chat limits Free is enforced with
* **limits:** ship the production player overflow buffer as the code default
* **marketplace:** retire the receipts-per-player limit

## 1.74.1 (2026-10-24)


Maintenance release without user-facing changes.

# 1.74.0 (2026-10-24)


### Bug Fixes

* **accounts:** purge Free accounts marked as deleted before


### Features

* **accounts:** purge expired Free accounts for good
* **stats:** keep purged accounts in the registered account count


### Performance Improvements

* **mongo:** create account collections only on their first write
* **mongo:** skip feature sweeps for accounts that never used the feature

## 1.73.1 (2026-10-22)


### Bug Fixes

* avoid pinning virtual threads during tenant index initialization

# 1.73.0 (2026-10-22)


### Bug Fixes

* **achievements:** include feature and quickstart sitemap routes
* add bounded player record reads for dashboard
* align journey fixtures with compact consented records
* allow canonical encoded broadcast IDs in project scope
* anchor inbox publications to server time
* **api-explorer:** bound configured Match and Shared payload frames
* **api:** bound configurable object request frames by BSON encoding
* attribute consented guest checkout without new event storage
* **blog:** expose actual modification time for article metadata
* **blog:** send only a text preview in the public blog list
* bound gateway admission to measured development capacity
* bound marketplace replay index lookups
* **chat:** honor independent admin limits for every plan
* complete tenant indexes before first writes
* **core:** share tenant transactions and player feature contracts
* **development:** capture all SMTP paths in local test mailbox
* enable scoped Items calls in API Explorer
* enumerate group indexes through the iterator contract
* expose bounded offline compact storage migration
* expose statistics in API explorer and sitemap
* **gift-codes:** retain null snapshots on value redemption replay
* honor admin-configured friends and pending limits
* import legacy inbox claim anchor
* **inbox:** bound serialized source provenance
* **inbox:** preserve legacy broadcast constructor mapping
* **inbox:** preserve original free text replay after policy changes
* include complete public feature pairs in sitemap
* initialize chat test clock after index setup
* **items:** expose complete public tier limits
* **items:** recognize canonical legacy purchase guards
* keep marketplace replay metadata on shared listings
* **marketing:** plan origin reads without named indexes
* **marketplace:** honor configured limits and retain owner reads
* **matches:** bound deletion and validate participation invariants
* **matches:** preserve unknown legacy authority and validate compact data
* **matches:** reject overflowing legacy integer fields before conversion
* **matches:** retain original ticket recovery beyond issue window
* measure verified studio journeys on existing records
* order bilateral friend fences and verify conflict reconciliation
* preserve servlet guard rejection status
* prove real friend write conflicts leave no partial state
* **realtime:** admit against the latest authenticated account budget
* **realtime:** bound delivery windows and honor shared poll budgets
* **realtime:** correlate subscriptions and bound every resync
* **realtime:** keep SDK fixtures fresh and provide Dev load probe
* **realtime:** observe tenant key revocation without replacing auth state
* reconcile full refunds against current Stripe invoices
* reconcile removed claimed inbox rewards during cold migration
* record paid checkout once and derive conversion journeys
* reject legacy achievement rewards after inbox handoff
* require analytics consent for paid source attribution
* return the actual shared rate-limit expiry
* return typed account from refund retry fixture
* **seo:** omit utility status pages from sitemap
* share lexical UUID lock order across social features
* **shared-objects:** bind cold checks to the resolved tenant
* **shared-objects:** expose revision-safe app explorer routes
* **shared-objects:** gate compact creation and avoid payload readback
* **shared-objects:** reject inconsistent catalog allocation before CAS
* **shared-objects:** require exact numeric payload CAS dialects
* **statistics:** add atomic player counters and bounded replay
* **statistics:** parse nested updates within the request context
* validate checkout returns before confirming activation
* verify achievement migration revision and format fences
* verify compact friends persistence and migration boundaries


### Features

* **achievements:** unlock progress with durable inbox rewards
* add atomic player marketplace with protected item returns
* add bounded hosted chat with durable receipts and moderation
* add bounded inbox and atomic protected reward claims
* **auth:** configure anonymous sign-in limits through system config
* compact gift-code consumption with verified source migration
* **friends:** add atomic relationships and public player lookup
* **giftcode:** grant server-owned player values atomically
* **groups:** add bounded transactional group membership and administration
* **inbox:** retain source-owned notices and compact recipient status
* **items:** add bounded inventory and atomic purchases
* **items:** attach source guards and stable offer references
* **items:** store immutable bases and compact instance deltas
* keep chat history local and bound shared server buffers
* **matches:** add bounded asynchronous matches and ranked run recovery
* **matches:** integrate compact inbox sources and bounded reads
* **matches:** separate compact settlement and detail retention
* **player-values:** add bounded atomic balances and offers
* **realtime:** add bounded independent return channel
* **realtime:** expose bounded Dev write-cost diagnostics
* settle legacy inbox rewards with source-owned grants
* **shared-objects:** add bounded transactional shared data and trusted notices
* **shared-objects:** add strict compact codecs and honor admin limits
* **shared-objects:** store compact identities with explicit cold migration


### Performance Improvements

* compact friend storage and preserve revision-safe migration
* compact group membership and pending storage
* compact player values with source-owned replay guards
* **matches:** measure complete cursor IO and bound UUID batches
* **statistics:** pack counters and replay guards without copied keys
* store achievement unlock bits and credit rewards atomically

## 1.72.1 (2026-10-20)


### Bug Fixes

* **blog:** send only a text preview in the public blog list

# 1.72.0 (2026-10-14)


### Features

* **auth:** verify a Cloudflare Turnstile token on dashboard signup

# 1.71.0 (2026-10-13)


### Bug Fixes

* **tracking:** remove the Meta Conversions API and the Meta pixel IDs


### Features

* **email:** open email sending for the Free tier with tight limits

# 1.70.0 (2026-10-13)


### Bug Fixes

* **account:** a Free account stays active while its game uses the API
* **blog:** default the new category and author fields for existing callers
* **news:** answer 403 instead of 500 when the news entry limit is reached


### Features

* **blog:** add a category and a named author to blog posts and filter the public list by category
* **limits:** publish the player overflow buffer and grace period in the feature limits
* **stats:** report every registered account in the public platform stats

# 1.69.0 (2026-10-12)


### Features

* **status:** add the mean backend response time to the status summary

## 1.68.1 (2026-10-11)


### Bug Fixes

* **config:** keep the config cache filled during a reload and refresh it on every pod

# 1.68.0 (2026-10-11)


### Bug Fixes

* **limits:** keep every Plus default between Basic and Pro
* **stripe:** conversion values and upgrade events per target tier
* **stripe:** process subscription events in other API versions
* **stripe:** skip the account cap on tier changes of existing accounts
* **tenancy:** keep findAndModify nullable in the first-write hook
* **validated-actions:** stop reading the cloud save on StartRun


### Features

* **leaderboard:** count slots per account and evict on full slots
* **limits:** leaderboard slots per account, boards per API key and the Free account cap
* **pricing:** add the Plus tier between Basic and Pro
* **rate-limit:** count account limits across all pods and enforce the soft limit
* **tenancy:** create an account database only on its first write

# 1.67.0 (2026-10-10)


### Features

* **admin:** serve node resources, history and alerts from Prometheus

## 1.66.2 (2026-10-05)


### Bug Fixes

* **gift-codes:** use primary reads for redemption transactions

## 1.66.1 (2026-10-02)


### Bug Fixes

* **status:** encode PromQL queries as URI variables

# 1.66.0 (2026-10-02)


### Bug Fixes

* **validated-actions:** break the bean cycle through the run start context
* **validated-actions:** show the rules part size in the sus package detail


### Features

* **status:** add public status API with 90-day regional availability
* **validated-actions:** archive sus runs with start context and package export

# 1.65.0 (2026-10-01)


### Bug Fixes

* **dashboard:** preserve overview error statuses
* **dashboard:** read legacy usage bucket identifiers safely
* **gift-codes:** bind redemption to the player session
* **gift-codes:** require the player session for every redemption
* **leaderboard:** count a requested API key directly in /limits so a foreign key id cannot reset the shared score count cache
* **rate-limit:** send Retry-After on crash report and user log 429s and never announce 0 seconds
* **ratelimit:** enforce hard limit with 429 on leaderboard submit and cloud save
* **release:** gate server publication on compatible clients
* **validated-actions:** refuse run tickets with a non-canonical base64 spelling
* **validated-actions:** scope evidence lookups by API key and finish row clean-up after errors


### Features

* **api-explorer:** forward the player session to every App API route that requires it
* **api-explorer:** proxy the Validated Actions player endpoints with the player session
* **dashboard:** add scoped operational overview endpoint
* **leaderboard:** count the score limit per API key
* **player-profile:** avatar, frame, badges and cosmetic unlocks with gift code grants
* **sitemap:** list the quickstart docs articles
* **validated-actions:** evidence upload, review list and leaderboard moderation
* **validated-actions:** server-checked runs with single-use tickets and rules
* **validated-actions:** server-owned player state with daily caps

## 1.64.8 (2026-09-23)


### Bug Fixes

* **cloud-save:** enforce opt-in project client versions
* **news:** allow project-scoped account keys on owned news items

## 1.64.7 (2026-09-05)


### Bug Fixes

* bind leaderboard submissions to user sessions
* **blog:** sanitize stored markdown content
* cover gift code transaction execution
* **gift-codes:** strengthen transaction consistency
* make gift code redemption atomic
* **mongo:** preserve tenant routing in transactions
* **release:** promote security hardening to production
* revoke inactive account session privileges
* **security:** align Mongo integration fixtures
* **security:** bind email recipients to project keys
* **security:** bound Mongo integration resources
* **security:** close audit follow-up gaps
* **security:** configure Testcontainers API
* **security:** enforce Mongo integration execution
* **security:** harden actuator credentials
* **security:** harden anonymous user tokens
* **security:** harden public log ingestion
* **security:** harden SMTP test targets
* **security:** isolate account key management
* **security:** isolate Mongo integration scheduling
* **security:** keep disabled change stream injectable
* **security:** prevent auth email enumeration
* **security:** protect global cache and index operations
* **security:** protect settings secrets in data exports
* **security:** prove auth timing floor regression
* **security:** remove production GA4 test endpoint
* **security:** stabilize auth timing regression
* **security:** verify real public auth timing paths
* **support:** enforce tenant-bound ticket access

## 1.64.6 (2026-08-24)


### Bug Fixes

* **users:** allow scoped user deletion

## 1.64.5 (2026-08-20)


### Bug Fixes

* **users:** scope statistics by api key

## 1.64.4 (2026-08-13)


Maintenance release without user-facing changes.

## 1.64.3 (2026-08-13)


### Bug Fixes

* **news:** publish scheduled entries automatically
* run server CI on local runners

## 1.64.2 (2026-08-08)


### Bug Fixes

* **api-keys:** honor never-expire account keys

## 1.64.1 (2026-08-07)


### Bug Fixes

* add conflict-safe cloud save revisions

# 1.64.0 (2026-08-07)


### Bug Fixes

* **users:** cover test account marker lifecycle
* **users:** include role in signin response
* **users:** remove BodySeasons test account marker


### Features

* **users:** mark internal test accounts

## 1.63.3 (2026-07-26)


### Bug Fixes

* **scheduling:** pin index maintenance outside the backup window

## 1.63.2 (2026-07-25)


### Bug Fixes

* **analytics:** repair traffic segmentation and filters

## 1.63.1 (2026-07-25)


### Bug Fixes

* **analytics:** rebuild behavior insights

# 1.63.0 (2026-07-19)


### Features

* **restore:** coordinate account-selective database restores

# 1.62.0 (2026-07-13)


### Features

* **auth:** add rotating refresh tokens

## 1.61.2 (2026-07-13)


### Bug Fixes

* **security:** encrypt retained cloud saves

## 1.61.1 (2026-07-13)


### Bug Fixes

* **auth:** accept long passwords at sign in
* **security:** bind and encrypt cloud saves
* **security:** encrypt cloud save admin operations
* **security:** migrate legacy cloud saves at startup

# 1.61.0 (2026-07-02)


### Features

* **user-management:** one-click Google auth via signInIfExists upsert sign-up

# 1.60.0 (2026-06-24)


### Features

* **localization:** backend storage, app + admin APIs, per-key limits

# 1.59.0 (2026-06-11)


### Bug Fixes

* add apple service test default
* add discord oauth test default
* **api-explorer:** send prefixed app api key
* **auth:** restore sessions from cookie
* enforce server coverage quality gates
* harden mongo integration tests and account limits
* keep server ci coverage gate deterministic
* provide test admin email default
* route api explorer app proxy internally
* stabilize remaining mongo integration assertions
* stabilize server test defaults in ci


### Features

* add admin api explorer proxy
* merge API explorer proxy into master
* proxy app endpoints in api explorer

# 1.58.0 (2026-06-05)


### Features

* **analytics:** behavior-analytics dimensions + admin endpoints

# 1.57.0 (2026-06-05)


### Features

* **analytics:** behavior analytics ingest + admin aggregations

# 1.56.0 (2026-06-03)


### Features

* **seo:** curate sitemap to needed public pages only
* **seo:** sitemap serves English unprefixed for horizon.pm

## 1.55.1 (2026-06-02)


### Bug Fixes

* null-safe session cache unless to stop 401s on cold cache

# 1.55.0 (2026-06-02)


### Features

* **i18n:** language-prefixed sitemap URLs + localized email links

## 1.54.5 (2026-05-22)


### Performance Improvements

* harden backend cache invalidation
* tune backend jvm and logging

## 1.54.4 (2026-05-22)


### Performance Improvements

* buffer feature telemetry and harden compression

## 1.54.3 (2026-05-22)


### Performance Improvements

* harden backend scheduling and async tasks

## 1.54.2 (2026-05-22)


### Bug Fixes

* **backend:** drop disabled mongo contributor from readiness probe group

## 1.54.1 (2026-05-22)


### Bug Fixes

* **blog-stats:** coerce $sum counters via Number to survive int64 promotion
* **security:** require authentication for admin API docs endpoints


### Performance Improvements

* **backend:** probes split, Tomcat sized for virtual threads, stop creating sessions on /api/v1/app
* **mongo:** index coverage, capped pagination, bulk-write retention sweeps
* **mongo:** kill collection scans on Stripe lookup, crash retention, sitemap

# 1.54.0 (2026-05-12)


### Features

* **system:** expose app region in version response

## 1.53.2 (2026-05-11)


### Bug Fixes

* **auth:** auto-reactivate soft-deleted accounts on re-login
* sync SystemConfig cache across backend pods via Mongo change stream

## 1.53.1 (2026-05-09)


### Bug Fixes

* expose multi-leaderboard limit in public feature limits

# 1.53.0 (2026-05-09)


### Features

* **leaderboard:** multi-board schema with slim scores

# 1.52.0 (2026-05-03)


### Features

* add user role update endpoint

# 1.51.0 (2026-04-30)


### Features

* support remote config glob filters

## 1.50.4 (2026-04-29)


### Bug Fixes

* preserve llm api keys on settings updates

## 1.50.3 (2026-04-29)


### Performance Improvements

* **remote-config:** use mongo bulk writes for imports

## 1.50.2 (2026-04-27)


### Bug Fixes

* **remote-config:** add filtered config lookup

## 1.50.1 (2026-04-27)


### Bug Fixes

* **health:** prevent edge caching of public health

# 1.50.0 (2026-04-27)


### Features

* **account-keys:** add scoped account keys

## 1.49.4 (2026-04-26)


### Bug Fixes

* support server-side user filters

## 1.49.3 (2026-04-26)


### Bug Fixes

* return Apple signup failures with proper status

## 1.49.2 (2026-04-25)


### Bug Fixes

* **user-management:** map InvalidApiKeyException to 403 instead of 401

## 1.49.1 (2026-04-20)


Maintenance release without user-facing changes.

# 1.49.0 (2026-04-20)


### Features

* **blog:** add summaries field for blog post summaries
* **blog:** add summaries field for per-language blog post summaries


### Performance Improvements

* **api-app:** reduce db round-trips across auth, crash-reports, user-logs, leaderboard
* **check-auth:** snapshot user state on session + atomic sliding update
* **crash-reports:** incremental user tracking, cached limit, atomic session mark
* **leaderboard/around:** facet around query, db-side bulk rank, count cache
* **user-logs:** async limit enforcement, cached count, bulk soft-delete

# 1.48.0 (2026-04-20)


### Features

* **apple-signin:** expose authStatus in SignUpResponse

# 1.47.0 (2026-04-20)


### Features

* **auth:** apple sign-in for accounts and users

## 1.46.2 (2026-04-19)


### Bug Fixes

* **email-template:** align RESERVED_SLUGS with token-only template variables

## 1.46.1 (2026-04-19)


### Bug Fixes

* **user-email:** drop horizon.pm link injection in account-SMTP path

# 1.46.0 (2026-04-19)


### Features

* **email:** allow leading underscore in template slug

## 1.45.2 (2026-04-18)


### Bug Fixes

* **user-management:** regenerate verification token on admin resend

## 1.45.1 (2026-04-18)


### Bug Fixes

* **async:** propagate AccountContextHolder to async executor threads

# 1.45.0 (2026-04-18)


### Features

* **app-api:** perf easy-wins + admin resend verification email

## 1.44.3 (2026-04-17)


### Bug Fixes

* **remote-config:** batch bulk-delete and bulk-upsert into single-round mongo writes


### Performance Improvements

* **app-api:** atomic $inc on redeem plus api-key from request context
* **app-api:** cache /remote-config/all responses per api key
* **app-api:** cache smtp config and email templates on send hot-path
* **app-api:** change-name via atomic updateFirst instead of findById+save
* **app-api:** skip getUserRank in /leaderboard/submit app path
* **app-api:** user-feedback submit uses context account plus count cache

## 1.44.2 (2026-04-17)


### Bug Fixes

* **user-auth:** scope google, email and anonymous identity per API key

## 1.44.1 (2026-04-17)


### Bug Fixes

* **api-keys:** treat legacy keys without key_type field as PROJECT

# 1.44.0 (2026-04-16)


### Features

* **account-api-keys:** add CRUD controller and service
* **api-keys:** add keyType field to distinguish PROJECT and ACCOUNT keys
* **api-keys:** add keyType filter overload to authenticateApiKey
* **api-keys:** expose keyType in responses and allow filtering
* **api-keys:** support custom key prefix and revoke reason
* **security:** add @SessionOnly annotation and interceptor
* **security:** add AccountApiKeyAuthentication token
* **security:** add AccountApiKeyAuthenticationFilter for X-Account-API-Key header
* **security:** audit-log mutations performed via account-api-key
* **security:** register AccountApiKeyAuthenticationFilter in SecurityConfig
* **security:** restrict sensitive endpoints to session auth via @SessionOnly
* **user-management:** add statistics endpoint for dashboard stats


### Performance Improvements

* **security:** add per-key rate-limit bucket for account api keys

## 1.43.1 (2026-04-14)


### Performance Improvements

* **blog:** embed adjacent posts in detail response to cut payload by 4.98MB

# 1.43.0 (2026-04-13)


### Features

* expose deleted api-key count and extended cloud-save statistics

## 1.42.1 (2026-04-12)


### Bug Fixes

* support SMTPS/STARTTLS auto-detection and unsaved-config tests

# 1.42.0 (2026-04-12)


### Features

* boost test coverage to 82% instructions, add 251 tests

# 1.41.0 (2026-04-11)


### Features

* add SMTP settings and system email template routing

# 1.40.0 (2026-04-11)


### Features

* **email-sending:** add email sending feature with template management and queue processing

## 1.39.6 (2026-04-11)


### Bug Fixes

* **remote-config:** add bulk delete endpoint and fix duplicate key error on soft-delete

## 1.39.5 (2026-04-11)


### Bug Fixes

* **remote-config:** raise bulk import limit from 100 to 10000 entries

## 1.39.4 (2026-04-11)


### Bug Fixes

* **remote-config:** raise DTO validation limit to 1024 so role-based limits apply

## 1.39.3 (2026-04-10)


### Bug Fixes

* **user-mgmt:** filter users by API key in getUsers endpoint

## 1.39.2 (2026-04-10)


### Bug Fixes

* **mail:** align default SMTP config with cluster Postfix relay

## 1.39.1 (2026-04-09)


### Bug Fixes

* **security:** resolve featureUsageFilter circular bean creation

# 1.39.0 (2026-04-09)


### Features

* **marketing:** admin marketing API backend

## 1.38.1 (2026-03-14)


### Bug Fixes

* add lastmod to static sitemap URLs for better Google indexing

# 1.38.0 (2026-03-06)


### Features

* add comparison pages to sitemap and improve index management

# 1.37.0 (2026-03-06)


### Features

* add cached EUR/USD exchange rate endpoint

## 1.36.2 (2026-03-01)


### Bug Fixes

* return 404 instead of 500 for NotFoundException and fix BrotliCompressionFilter order

## 1.36.1 (2026-02-27)


### Bug Fixes

* pass release version to Docker build for correct /version endpoint

# 1.36.0 (2026-02-27)


### Bug Fixes

* move commit command to parent workspace root
* refactor CLAUDE.md to remove rules now in workspace root
* **remote-config:** change limit counting from per-API-key to per-account
* send GA4 conversion events for all users regardless of GCLID


### Features

* **public-api:** add feature-limits endpoint for all tiers

# 1.35.0 (2026-02-24)


### Bug Fixes

* **usermanagement:** move password min-length validation to email signup logic


### Features

* **backend:** add app.version property with Gradle resource filtering
* **backend:** add GET /api/v1/public/system/version endpoint

## 1.34.2 (2026-02-22)


### Bug Fixes

* **blog:** exclude own blog from slug uniqueness check on update

## 1.34.1 (2026-02-22)


### Bug Fixes

* stagger scheduled task startup delays to prevent liveness probe failures
* **tracking:** use v4 UUID format for Bing CAPI pageLoadId and log error response body

# 1.34.0 (2026-02-22)


### Features

* add cloud save update endpoint, days-based account lifecycle, and Bing CAPI
* **sdk:** add public SDK resources endpoint

# 1.33.0 (2026-02-21)


### Bug Fixes

* **users:** add missing deleted-status filter to cleanup query


### Features

* **crash:** add crash reporting entities
* **crash:** add repositories and MongoDB multi-tenant config
* **crash:** add request and response DTOs
* **crash:** add retention cleanup task
* **crash:** add service and controllers for crash reporting
* **crash:** add system config keys for crash report limits and retention

# 1.32.0 (2026-02-21)


### Features

* **crash:** add crash reporting feature

# 1.31.0 (2026-02-21)


### Features

* **support:** include updatedAt in ticket list response

## 1.30.1 (2026-02-20)


### Bug Fixes

* **seo:** remove auth pages from sitemap and fix blog slug truncation

# 1.30.0 (2026-02-20)


### Features

* **support:** allow anonymous ticket creation without guest email

## 1.29.2 (2026-02-20)


Maintenance release without user-facing changes.

## 1.29.1 (2026-02-20)


### Bug Fixes

* **account:** complete data export with settings, testimonials, sessions, and missing fields
* **gift-codes:** ensure isActive defaults to true on creation and allow re-creation after soft-delete
* remove erroneous googleId assignment in anonymous user creation
* **tickets:** fix createdAt 1970 timestamp and guest ticket 400 error with integration tests
* **user-logs:** remove internal accountId from UserLogResponse DTO

# 1.29.0 (2026-02-19)


### Bug Fixes

* **tracking:** disable Bing CAPI until pilot activation


### Features

* add Meta CAPI and Bing CAPI configuration properties
* add PublicCollectController for server-side tracking
* add server-side tracking feature DTOs
* implement BingConversionsClient for server-side Bing CAPI
* implement Ga4TrackingClient for server-side GA4 events
* implement MetaConversionsClient for server-side Meta CAPI
* implement TrackingDispatcherService with client stubs

## 1.28.1 (2026-02-19)


### Bug Fixes

* **seo:** consolidate domain defaults to horizon.pm

# 1.28.0 (2026-02-17)


### Features

* **seo:** add separate sitemap base URL property

# 1.27.0 (2026-02-16)


### Features

* **seo:** add dynamic sitemap.xml endpoint with blog posts

# 1.26.0 (2026-02-15)


### Features

* **blog:** add image consistency check and improve image retrieval flow

# 1.25.0 (2026-02-15)


### Features

* **blog:** add admin endpoint to retrieve blog post images

# 1.24.0 (2026-02-15)


### Features

* **blog:** expose hasImage field in blog response DTO

# 1.23.0 (2026-02-15)


### Features

* **blog:** add URL-friendly slug support for blog posts

# 1.22.0 (2026-02-15)


### Features

* **blog:** accept slug or UUID in public blog endpoints
* **blog:** add slug field to Blog entity with unique index
* **blog:** add slug field to PublicBlogResponse and BlogResponse DTOs
* **blog:** add slug finder methods to BlogRepository
* **blog:** add slug generation and lookup to BlogService
* **blog:** add startup migration to generate slugs for existing posts
* **blog:** use slug in imageUrl paths

# 1.21.0 (2026-02-14)


### Features

* **blog:** add blog image upload and serve via MongoDB GridFS

# 1.20.0 (2026-02-13)


Maintenance release without user-facing changes.

# 1.19.0 (2026-02-12)


### Features

* **auth:** grant actuator user admin role for n8n blog automation

# 1.18.0 (2026-02-11)


### Bug Fixes

* align commit workflow with frontend and document semantic-release


### Features

* add disposable email blocking and admin accounts list caching

# 1.17.0 (2026-02-09)


### Features

* **blog:** add blog management feature with admin and public endpoints

## 1.16.1 (2026-02-08)


### Bug Fixes

* move customer testimonial endpoints to /api/v1/admin/ and store gift code on entity

# 1.16.0 (2026-02-08)


### Features

* **testimonial:** add approval reward email template with gift code display
* **testimonial:** add customer DTOs and repository query methods
* **testimonial:** add customer submission and admin review endpoints
* **testimonial:** add customer submission fields and reward system config
* **testimonial:** implement submission, review, and gift code reward logic
* **testimonial:** trigger release for customer submission and review endpoints

# 1.15.0 (2026-02-04)


### Features

* enhance GA4 conversion tracking with dedicated event methods and GCLID extraction

# 1.14.0 (2026-01-30)


### Features

* add test endpoint for GA4 conversion service

# 1.13.0 (2026-01-30)


### Features

* add Google Ads conversion tracking for free account signups

## 1.12.1 (2026-01-28)


### Bug Fixes

* **security:** register DaoAuthenticationProvider for HTTP Basic auth

# 1.12.0 (2026-01-28)


### Features

* **security:** enable HTTP Basic auth for actuator/prometheus endpoint

# 1.11.0 (2026-01-28)


### Features

* allow all authenticated users to update their own GCLID

## 1.10.3 (2026-01-28)


### Bug Fixes

* add startup log message for better observability

## [Unreleased]

# 1.10.0 (2026-01-28)


### Features

* add GCLID tracking and GA4 server-side conversion events
* optimize ticket queries, improve test infrastructure, and enhance error handling
* add security headers and bulk rank calculation
* add gift code redemption cleanup task
* add caching to user feedback statistics

### Bug Fixes

* propagate account context to virtual threads in GiftCodeService
* set AccountContextHolder in GiftCodeServiceUnitTest for virtual thread context propagation

### Performance Improvements

* optimize API key fetching to reduce N+1 queries
* replace in-memory log aggregation with MongoDB aggregation pipeline
* replace in-memory statistics calculation in LeaderboardRepositoryCustomImpl
* batch user count queries in AccountUsageService
* make email sending asynchronous with @Async annotation

## 1.9.7 (2026-01-20)


### Bug Fixes

* enable Spring scheduling for scheduled tasks to run

## 1.9.6 (2025-12-14)


### Bug Fixes

* use manual JSON parsing when Stripe deserializer fails

## 1.9.5 (2025-12-14)


### Bug Fixes

* add diagnostic logging to Stripe webhook for debugging

## 1.9.4 (2025-12-14)


### Bug Fixes

* extract role from session metadata in Stripe webhook

## 1.9.3 (2025-12-14)


### Bug Fixes

* handle empty Optional in Stripe webhook account resolution

## 1.9.2 (2025-12-14)


### Bug Fixes

* allow webhook endpoints through security filter

## 1.9.1 (2025-12-09)


### Bug Fixes

* return empty response instead of 404 for missing LLM settings

# 1.9.0 (2025-12-07)


### Bug Fixes

* add missing EmailService mock in GoogleSignInServiceTest


### Features

* add server-side logging to MongoDB with rate limiting

# 1.8.0 (2025-12-07)


### Features

* add admin email notifications for new accounts and support tickets
* integrate email service into support ticket functionality

# 1.7.0 (2025-12-07)


### Features

* enhance user feedback functionality with additional fields and email verification endpoint

# 1.6.0 (2025-12-05)


### Features

* add Discord invite code retrieval and update email templates for dark mode support

# 1.5.0 (2025-12-04)


### Features

* update Google sign-in flow to include redirect URI in requests

# 1.4.0 (2025-12-04)


### Features

* add Google redirect URI configuration for OAuth integration

# 1.3.0 (2025-12-04)


### Bug Fixes

* enhance ProductService and PublicProductController tests for price and payment link functionalities


### Features

* implement Stripe price cache management with refresh and status endpoints

# 1.2.0 (2025-12-04)


### Features

* add testimonial management feature with public and admin APIs

# 1.1.0 (2025-12-04)


### Features

* add public platform statistics endpoint

# 1.0.0 (2025-12-03)


### Features

* add semantic-release automation and input validation security

# Changelog

All notable changes to this project will be documented in this file.

This file is automatically updated by [semantic-release](https://github.com/semantic-release/semantic-release).
