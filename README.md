# Identifix API integration and MCP server: connect Identifix to ChatGPT, Claude and any AI agent

**Identifix API integration and MCP server by Cotlet.dev: yes, Claude, ChatGPT and other AI agents can work in your Identifix account.** Identifix has no official MCP server and no ChatGPT or Claude app; its SDK is for shop software providers only (checked 26 Nov 2026). Cotlet.dev connects your own signed-in Identifix account to any AI agent, so you ask in plain words and the AI helps you find confirmed fixes for a code, pull procedures and schematics, and read the weekly shop reports.

## What you can ask

> Find the most confirmed fixes in Direct-Hit for a 2012 Chevy Silverado with code P0300 and list the top 5 with the test that proves each.

> Before I order a part for this car and symptom, show how many confirmed fixes Direct-Hit lists per part and which tests come first.

> Pull the wiring diagram and the repair procedure for the blower motor circuit on this vehicle and download them.

> What does Direct-Hit list as labor time for these 5 jobs, and which job has no time listed?

> Create an estimate for this customer and vehicle with these two jobs and schedule it for Thursday 9am. Save it as a draft for my OK.

## What independent repair shop owners and technicians ask their AI to do in Identifix

From independent repair shop owners and technicians' posts on Reddit, forums, review sites and the Identifix help center (checked 26 Nov 2026).

| Job | Ask your AI | Make it repeat |
|---|---|---|
| Confirmed fixes for a code | "Find the most confirmed fixes in Direct-Hit for a 2012 Chevy Silverado with code P0300 and list the top 5 with the test that proves each." | When you ask |
| Pattern failures before ordering parts | "Before I order a part for this car and symptom, show how many confirmed fixes Direct-Hit lists per part and which tests come first." | When you ask |
| Wiring diagram and procedure | "Pull the wiring diagram and the repair procedure for the blower motor circuit on this vehicle and download them." | When you ask |
| Labor time for a job | "What does Direct-Hit list as labor time for these 5 jobs, and which job has no time listed?" | Your own endpoint, called from a sheet or n8n |
| New estimate and appointment in Shop Manager | "Create an estimate for this customer and vehicle with these two jobs and schedule it for Thursday 9am. Save it as a draft for my OK." | When you ask |
| Weekly numbers for the owner | "Pull last week's technician report, payments and receivables from Shop Manager Reports and put them in a sheet." | Weekly |
| Parts vendors set up | "Check which parts vendors are connected in Shop Manager and which logins have expired. Do not change anything." | When you ask |
| Subscription, seats and refund | "Where do I see my Identifix subscriptions and seats, what is the cancel or refund route, and what is the support phone for billing?" | When you ask |

Your AI asks you before it sends, books, replies or changes anything. Payments stay in your hands.

## Identifix API

Identifix has no public API; the Direct-Hit SDKs go to shop management system providers after an application, and Shop Manager has fixed partner connections the shop switches on (checked 26 Nov 2026). With Cotlet.dev you build your own Identifix API: show your AI agent a job once in your signed-in Identifix account, save it as an endpoint and call it from n8n, Make, Zapier or your own code. How it works: https://cotlet.dev/integrations/api/identifix

Endpoints you can build in a few minutes (none of them exists until you build it):

- `confirmed-fixes`: Confirmed fixes for a vehicle and a code or symptom
- `weekly-numbers`: Technician report, payments and receivables from Shop Manager
- `vendor-status`: Connected parts vendors in Shop Manager and expired logins
- `labor-times`: Direct-Hit labor time for a list of jobs, with missing times named
- `fixes-per-part`: Confirmed fixes per part for a vehicle and a symptom

Call one with your Cotlet API key: `POST https://cotlet.dev/api/v1/custom/confirmed-fixes`. One call runs up to 90 seconds, writes wait for your OK, payments are blocked.

## Connect in 2 minutes

Get your API key at https://cotlet.dev/app and export it as `COTLET_API_KEY`.

### Claude Code

```bash
claude mcp add --transport http cotlet https://cotlet.dev/mcp/v1 --header "Authorization: Bearer $COTLET_API_KEY"
```

### ChatGPT

Settings → Apps → add connector URL `https://cotlet.dev/mcp/v1`, then sign in with Cotlet.dev. No API key needed.

### Cursor

Copy `.cursor/mcp.json` from this repo into your project:

```json
{
  "mcpServers": {
    "cotlet": {
      "url": "https://cotlet.dev/mcp/v1",
      "headers": {
        "Authorization": "Bearer ${COTLET_API_KEY}"
      }
    }
  }
}
```

## Run it locally (stdio)

This repo is a real MCP server. It speaks MCP over stdio, lists its Identifix tools without any key, and forwards every tool call to the hosted Cotlet.dev server. The hosted URL above stays the recommended way. Use this when your client only starts local servers.

```json
{"mcpServers":{"identifix":{"command":"uvx","args":["identifix-mcp"],"env":{"COTLET_API_KEY":"your-key"}}}}
```

Or with Docker:

```bash
docker build -t identifix-mcp .
docker run -i --rm -e COTLET_API_KEY identifix-mcp
```

Tools: `identifix_guide`, `identifix_status`, `identifix_open`, `identifix_read`, `identifix_click`, `identifix_type`, `identifix_close`. Without `COTLET_API_KEY` a tool call answers: "Set COTLET_API_KEY. Get a key at https://cotlet.dev/app".

## Command line

Python 3.10+, nothing else to install. From PyPI:

```bash
pip install identifix-mcp        # or run it once: uvx identifix-mcp connect
identifix-mcp connect
```

Or straight from this repo:

```bash
export COTLET_API_KEY="your-key"
python3 identifix_agent.py connect   # ready config for Claude Code, Cursor, ChatGPT
python3 identifix_agent.py status    # is Identifix ready in your Cotlet.dev account
python3 identifix_agent.py guide     # Identifix screens and sign-in link
python3 identifix_agent.py read      # open Identifix, read the page, close the browser
python3 identifix_agent.py tools     # list Cotlet.dev tools
python3 identifix_agent.py serve     # start the stdio MCP server (same as no argument)
```

## What you can ask your AI to do in Identifix

These are real jobs Identifix users asked about. Cotlet lets ChatGPT, Claude or any MCP client do them in your own signed-in Identifix account.

### Diagnosis in Direct-Hit

#### Can ChatGPT or Claude find the most confirmed fixes in Identifix Direct-Hit for a vehicle and a code?

Yes. With Cotlet, your agent searches Direct-Hit in your signed-in Identifix account for the vehicle and code you give and lists the top confirmed fixes with the test for each, as the screen shows them. It does not invent fixes.

Ask your agent: "Find the most confirmed fixes in Direct-Hit for a 2012 Chevy Silverado with code P0300 and list the top 5 with the test that proves each."

As an API endpoint: Yes. Do the search once with your agent in Cotlet and save it as an endpoint that takes a vehicle and a code, then call it from n8n, Make, Zapier or a script.

#### Can ChatGPT or Claude show pattern failures in Identifix before I order a part?

Yes. With Cotlet, your agent opens Confirmed Fixes in your signed-in Direct-Hit account for the car and symptom, counts the confirmed fixes listed per part and shows which tests come first. It only reads.

Ask your agent: "For this car and symptom, show how many confirmed fixes Direct-Hit lists per part and which tests come first, before I order anything."

#### Can ChatGPT or Claude pull a wiring diagram and repair procedure from Identifix and download them?

Yes. With Cotlet, your agent opens Repair Information in your signed-in Direct-Hit account for the vehicle, finds the wiring diagram and the repair procedure you name and downloads both as files. It only reads.

Ask your agent: "Pull the wiring diagram and the repair procedure for the blower motor circuit on this vehicle from Direct-Hit and download them."

#### Can ChatGPT or Claude look up labor time for a list of jobs in Identifix Direct-Hit?

Yes. With Cotlet, your agent looks up each job in your signed-in Direct-Hit Pro account and lists the labor time shown, and it says which jobs have no time listed. It only reads.

Ask your agent: "What does Direct-Hit list as labor time for these 5 jobs on this vehicle, and which job has no time listed?"

As an API endpoint: Yes. Save the lookup as an endpoint in Cotlet that takes a vehicle and a list of jobs and returns the times as JSON, and call it from n8n, Make or a script.

### Estimates and scheduling

#### Can ChatGPT or Claude create an estimate and an appointment in Identifix Shop Manager?

Yes. With Cotlet, your agent opens Jobs in the Shop in your signed-in Shop Manager, starts a New Estimate for the customer and vehicle with your two jobs and sets the appointment. It saves a draft. Nothing is saved as final until you say yes.

Ask your agent: "Create a Shop Manager estimate for this customer and vehicle with these two jobs and schedule it for Thursday 9am. Save it as a draft for my OK."

### Reports and vendors

#### Can ChatGPT or Claude pull my weekly numbers from Identifix Shop Manager reports into a sheet?

Yes. Shop Manager reports can be viewed and exported on their own. With Cotlet, your agent runs the technician report, Payments report and receivables in your signed-in account and puts the numbers in a Google Sheet signed in in the same Cloud Browser.

Ask your agent: "Pull last week's technician report, payments and receivables from Shop Manager Reports and put them in one Google Sheet."

As an API endpoint: Yes. Save the weekly pull as an endpoint in Cotlet and call it every Monday from n8n, Make or Zapier to add the numbers to Google Sheets.

#### Can ChatGPT or Claude check which parts vendors are connected in Identifix Shop Manager?

Yes. With Cotlet, your agent opens Parts, Vendors and the API Connections tab in your signed-in Shop Manager and lists which vendors, such as PartsTech, are connected and which logins have expired. It changes nothing.

Ask your agent: "Check which parts vendors are connected in Shop Manager and which logins have expired. Do not change anything."

As an API endpoint: Yes. Save the check as an endpoint in Cotlet and call it every week from n8n, Make or Zapier to get a list of expired vendor logins.

### Account and billing

#### Can ChatGPT or Claude show my Identifix subscriptions and seats and the cancel or refund route?

Partly. With Cotlet, your agent reads the subscriptions and seats shown in your signed-in Identifix account and finds the support contact for billing on Identifix's contact page. Cotlet does not cancel or pay for anything.

Ask your agent: "Show my Identifix subscriptions and seats, the cancel or refund route, and the support phone for billing."

## Questions from Identifix users

**Does Identifix have an API?**

Identifix has no public API; the Direct-Hit SDKs go to shop management system providers after an application, and Shop Manager has fixed partner connections the shop switches on (checked 26 Nov 2026). With Cotlet.dev you build your own Identifix API on your signed-in account and call it from n8n, Make or your own code: https://cotlet.dev/integrations/api/identifix

**How do I connect Identifix to ChatGPT?**

Add Cotlet.dev as an app in ChatGPT (Settings → Apps, connector URL `https://cotlet.dev/mcp/v1`), sign in to Identifix once in your Cotlet.dev Cloud Browser, and ask ChatGPT in plain words. No code and no Identifix API key.

**Is there a way to use Claude with Identifix?**

Yes. In Claude Code run the one-line `claude mcp add` command above; in the Claude app add `https://cotlet.dev/mcp/v1` as a custom connector. Claude then works in your own Identifix account.

**Is there a Identifix MCP server?**

Identifix has no official MCP server for your account. Cotlet.dev is a hosted MCP server that works in your own Identifix account for you, with Claude, ChatGPT, Cursor, Codex, n8n, Make and Zapier.

**Does Identifix have an API or MCP server?**

Identifix has no official MCP server (checked 26 Nov 2026). Its SDK goes only to shop software providers. Cotlet.dev works in your own Direct-Hit and Shop Manager accounts in a browser.

**Can AI use Direct-Hit confirmed fixes for me?**

Yes. It searches Direct-Hit with your login for the vehicle and code you give it and lists what the screen shows. It does not invent fixes.

## Find it on

- [Identifix on Cotlet.dev](https://cotlet.dev/integrations/mcp/identifix?utm_source=github&utm_medium=readme&utm_campaign=identifix&utm_content=find)
- [PyPI package identifix-mcp](https://pypi.org/project/identifix-mcp/)
- [Odel](https://odel.app/modules/cotlet/identifix)
- [mcpbeat](https://mcpbeat.com/mcp-servers/cotlet/identifix/)

## Also works with

- [Mangomint MCP](https://github.com/cotlet-connect/mangomint-mcp)
- [Wanderlog MCP](https://github.com/cotlet-connect/wanderlog-mcp)
- [SmugMug MCP](https://github.com/cotlet-connect/smugmug-mcp)
- [Garmin Connect MCP](https://github.com/cotlet-connect/garmin-mcp)
- [Housecall Pro MCP](https://github.com/cotlet-connect/housecall-pro-mcp)
- [Medium MCP](https://github.com/cotlet-connect/medium-mcp)
- [Crexi MCP](https://github.com/cotlet-connect/crexi-mcp)
- [DistroKid MCP](https://github.com/cotlet-connect/distrokid-mcp)
- [LinkedIn MCP](https://github.com/cotlet-connect/linkedin-mcp)
- [EstimateOne MCP](https://github.com/cotlet-connect/estimateone-mcp)
- [Google Search Console MCP](https://github.com/cotlet-connect/google-search-console-mcp)
- [Lichess MCP](https://github.com/cotlet-connect/lichess-mcp)
- [Strava MCP](https://github.com/cotlet-connect/strava-mcp)
- [StreamElements MCP](https://github.com/cotlet-connect/streamelements-mcp)
- [Meetup MCP](https://github.com/cotlet-connect/meetup-mcp)
- [AccuRanker MCP](https://github.com/cotlet-connect/accuranker-mcp)
- [GetYourGuide MCP](https://github.com/cotlet-connect/getyourguide-mcp)
- [Idealista MCP](https://github.com/cotlet-connect/idealista-mcp)
- [Riverside MCP](https://github.com/cotlet-connect/riverside-mcp)
- [Udemy MCP](https://github.com/cotlet-connect/udemy-mcp)
- [Faire MCP](https://github.com/cotlet-connect/faire-mcp)
- [Teachable MCP](https://github.com/cotlet-connect/teachable-mcp)
- [Vagaro MCP](https://github.com/cotlet-connect/vagaro-mcp)
- [Buildertrend MCP](https://github.com/cotlet-connect/buildertrend-mcp)
- [Zoopla MCP](https://github.com/cotlet-connect/zoopla-mcp)
- [Dribbble MCP](https://github.com/cotlet-connect/dribbble-mcp)
- [Hostelworld MCP](https://github.com/cotlet-connect/hostelworld-mcp)
- [Mashvisor MCP](https://github.com/cotlet-connect/mashvisor-mcp)
- [Rent Manager MCP](https://github.com/cotlet-connect/rent-manager-mcp)
- [ThriveCart MCP](https://github.com/cotlet-connect/thrivecart-mcp)
- [Fresha MCP](https://github.com/cotlet-connect/fresha-mcp)
- [Booksy MCP](https://github.com/cotlet-connect/booksy-mcp)
- [BookingKoala MCP](https://github.com/cotlet-connect/bookingkoala-mcp)
- [Milanote MCP](https://github.com/cotlet-connect/milanote-mcp)
- [Partiful MCP](https://github.com/cotlet-connect/partiful-mcp)
- [Contractor Foreman MCP](https://github.com/cotlet-connect/contractor-foreman-mcp)
- [Pixieset MCP](https://github.com/cotlet-connect/pixieset-mcp)
- [GlossGenius MCP](https://github.com/cotlet-connect/glossgenius-mcp)
- [ZenMaid MCP](https://github.com/cotlet-connect/zenmaid-mcp)
- [AroFlo MCP](https://github.com/cotlet-connect/aroflo-mcp)
- [Simpro MCP](https://github.com/cotlet-connect/simpro-mcp)
- [Workiz MCP](https://github.com/cotlet-connect/workiz-mcp)
- [Kickserv MCP](https://github.com/cotlet-connect/kickserv-mcp)
- [Service Autopilot MCP](https://github.com/cotlet-connect/service-autopilot-mcp)
- [Mindbody MCP](https://github.com/cotlet-connect/mindbody-mcp)
- [DaySmart MCP](https://github.com/cotlet-connect/daysmart-mcp)
- [Acuity Scheduling MCP](https://github.com/cotlet-connect/acuity-scheduling-mcp)
- [Jane App MCP](https://github.com/cotlet-connect/jane-app-mcp)
- [FieldEdge MCP](https://github.com/cotlet-connect/fieldedge-mcp)
- [Phorest MCP](https://github.com/cotlet-connect/phorest-mcp)
- [DINGG MCP](https://github.com/cotlet-connect/dingg-mcp)
- [Invoice Simple MCP](https://github.com/cotlet-connect/invoice-simple-mcp)
- [PhotoShelter MCP](https://github.com/cotlet-connect/photoshelter-mcp)
- [RazorSync MCP](https://github.com/cotlet-connect/razorsync-mcp)
- [ShootProof MCP](https://github.com/cotlet-connect/shootproof-mcp)
- [Invoice2go MCP](https://github.com/cotlet-connect/invoice2go-mcp)
- [Appointy MCP](https://github.com/cotlet-connect/appointy-mcp)
- [Contractor+ MCP](https://github.com/cotlet-connect/contractor-plus-mcp)
- [Petpooja MCP](https://github.com/cotlet-connect/petpooja-mcp)
- [Teachers Pay Teachers MCP](https://github.com/cotlet-connect/teachers-pay-teachers-mcp)
- [Bloom MCP](https://github.com/cotlet-connect/bloom-mcp)
- [hipages MCP](https://github.com/cotlet-connect/hipages-mcp)
- [ServiceSeeking MCP](https://github.com/cotlet-connect/serviceseeking-mcp)
- [MyJobQuote MCP](https://github.com/cotlet-connect/myjobquote-mcp)
- [MyBuilder MCP](https://github.com/cotlet-connect/mybuilder-mcp)
- [Yelp for Business MCP](https://github.com/cotlet-connect/yelp-for-business-mcp)
- [Rosie MCP](https://github.com/cotlet-connect/rosie-mcp)
- [Roofr MCP](https://github.com/cotlet-connect/roofr-mcp)
- [FieldPulse MCP](https://github.com/cotlet-connect/fieldpulse-mcp)
- [YourTradebase MCP](https://github.com/cotlet-connect/yourtradebase-mcp)
- [JobNimbus MCP](https://github.com/cotlet-connect/jobnimbus-mcp)
- [Ascora MCP](https://github.com/cotlet-connect/ascora-mcp)
- [eLocal MCP](https://github.com/cotlet-connect/elocal-mcp)
- [Alto MCP](https://github.com/cotlet-connect/alto-mcp)
- [Rightmove Plus MCP](https://github.com/cotlet-connect/rightmove-plus-mcp)
- [TurboTenant MCP](https://github.com/cotlet-connect/turbotenant-mcp)
- [Innago MCP](https://github.com/cotlet-connect/innago-mcp)
- [Property Finder MCP](https://github.com/cotlet-connect/property-finder-mcp)
- [LoopNet MCP](https://github.com/cotlet-connect/loopnet-mcp)
- [Dotloop MCP](https://github.com/cotlet-connect/dotloop-mcp)
- [SkySlope MCP](https://github.com/cotlet-connect/skyslope-mcp)
- [ShowingTime MCP](https://github.com/cotlet-connect/showingtime-mcp)
- [connectMLS MCP](https://github.com/cotlet-connect/connectmls-mcp)
- [WebPT MCP](https://github.com/cotlet-connect/webpt-mcp)
- [Tebra MCP](https://github.com/cotlet-connect/tebra-mcp)
- [ChiroTouch MCP](https://github.com/cotlet-connect/chirotouch-mcp)
- [ChiroFusion MCP](https://github.com/cotlet-connect/chirofusion-mcp)
- [Semble MCP](https://github.com/cotlet-connect/semble-mcp)
- [Nookal MCP](https://github.com/cotlet-connect/nookal-mcp)
- [Cliniko MCP](https://github.com/cotlet-connect/cliniko-mcp)
- [Gentu MCP](https://github.com/cotlet-connect/gentu-mcp)
- [splose MCP](https://github.com/cotlet-connect/splose-mcp)
- [Physitrack MCP](https://github.com/cotlet-connect/physitrack-mcp)
- [ALLDATA MCP](https://github.com/cotlet-connect/alldata-mcp)
- [Mitchell 1 ProDemand MCP](https://github.com/cotlet-connect/mitchell1-mcp)
- [Worldpac speedDIAL MCP](https://github.com/cotlet-connect/worldpac-mcp)
- [RepairLink MCP](https://github.com/cotlet-connect/repairlink-mcp)
- [PartsTech MCP](https://github.com/cotlet-connect/partstech-mcp)
- [Fullbay MCP](https://github.com/cotlet-connect/fullbay-mcp)
- [Shopmonkey MCP](https://github.com/cotlet-connect/shopmonkey-mcp)
- [All apps connected through Cotlet.dev](https://github.com/cotlet-connect)

---

More: https://cotlet.dev/integrations/mcp/identifix?utm_source=github&utm_medium=readme&utm_campaign=identifix

Start free: https://cotlet.dev/signup?app=identifix&utm_source=github&utm_medium=readme&utm_campaign=identifix
