# plugin-platform-namecheap

Namecheap for Liminal's platform: your domains and their records through Namecheap's API, and Dynamic DNS keeping
hosts at this network's public address.

The user's words (2026-11-08): "lets create a namecheap platform plugin that utilizes the API to create a dynamic DNS
method, as well as manage domains"; on its settings: "again, all the settings are stored on a login-app db", "but we
are not integrating login-app right now".

## What it does

A machine plugin of the platform (`liminal_libs.machines.MachinePlugin`, plugin API 2.2, its icon the globe):

- **The account**: every domain (its expiry, auto-renewal, registrar lock, whether it is on Namecheap's DNS, its
  privacy), the balance, and the records of each domain on Namecheap's DNS. Whether names are free to register
  (read only).
- **Records set and removed**, every other record and the mail setting kept (below).
- **Dynamic DNS**: each host set is checked every few minutes against this network's public IPv4 address, and
  updated when they differ.
- **Nothing that spends**: no domain is registered, renewed, reactivated or transferred from it, and no
  nameserver is changed.

While it is attached to the platform app, it reads the account every quarter of an hour and checks the Dynamic DNS
hosts every `NAMECHEAP_DDNS_MINUTES` (5), in a thread of its own. Detached (the platform ending, the plugin disabled
or not valid), nothing of it runs. The platform's page draws what it read last (no request is made to answer it):
the Dynamic DNS hosts, the domains and each zone in tables, the account in the facts on the right, and two actions,
**Refresh** and **Update DNS now** (liminal-platform 0.5.0 and later draw them). With liminal-platform 0.6.0 and
later, each zone's records are set and removed from the page too (below).

## From the platform's page

Under each zone's table, **Set a record…** opens a form: the host (`@` for the domain itself), the type (each with what
it holds, and whether it replaces the host's record of its type or is added beside the others), the address, the TTL
and, for an MX record, its preference. Each record has a **Remove**. Nothing is written until you confirm the change:
the confirmation names the host, the type and the address in the domain, and says that every other record and the mail
setting are kept and that the zone is saved to a backup first. The answer says what was done, where the backup is and
whether the zone read back holds every record as written (or what is missing, and the command that puts it back).

A zone with Dynamic DNS hosts is refused first, as from the command line; the page then asks a second time, naming
what may happen to them ("Write anyway?"), and writes only on that second yes. A zone that no write could keep whole
(a CAA or SRV record, a record turned off) has no form, and its note says why.

## Setting it up

1. **Turn API access on** (production): Namecheap's dashboard, Profile > Tools > Business & Dev Tools >
   Namecheap API Access > ON. Namecheap opens production API access to accounts that meet its requirements (its
   FAQ names a number of domains, a balance or a past spend); otherwise its support can open it. The API key is
   shown there. The sandbox (https://www.sandbox.namecheap.com) is open to anyone, with an account of its own.
2. **Whitelist this network's address** on the same page: Whitelisted IPs > Edit > Add IP. Namecheap takes IPv4
   addresses alone; the plugin connects over IPv4. `python -m plugin_platform_namecheap ip` prints this network's
   address as the plugin finds it (no setting needed).
3. **Dynamic DNS**, for each domain whose hosts it keeps: Domain List > Manage > Advanced DNS > Dynamic DNS > ON. The
   Dynamic DNS password is shown there (each domain has its own). Then add each host as an **A + Dynamic DNS
   Record** under Host Records (home, @ or *; any address: the first update replaces it). Dynamic DNS needs the
   domain on Namecheap's DNS (BasicDNS, PremiumDNS or FreeDNS) and keeps IPv4 (A) records alone.
4. **Enter the settings**: on the platform's page, the plugin's **Settings…** (liminal-platform 0.9.0) asks for each
   one below, the key and the Dynamic DNS password typed hidden; a field left empty keeps its value, and no value is
   ever shown back. They are pairs the plugin asks of the login of the app it is attached to, each named by its
   variable (NAMECHEAP_API_KEY is the pair `namecheap-api-key`): today the platform's login keeps them as your user
   environment variables (so they hold across a restart), and the plugin reads them at once. Once the platform binds
   the login app, they are the signed-in user's pairs there instead. Setting the variables yourself works too.

| Variable | | |
|---|---|---|
| `NAMECHEAP_API_USER` | the API | your Namecheap username |
| `NAMECHEAP_API_KEY` | the API (secret) | the key of step 1 |
| `NAMECHEAP_USERNAME` | optional | the account the commands act on (the API user's own unless set) |
| `NAMECHEAP_CLIENT_IP` | optional | the whitelisted IPv4 address sent as ClientIp (this network's address unless set) |
| `NAMECHEAP_SANDBOX` | optional | `1`: Namecheap's sandbox instead of production |
| `NAMECHEAP_DDNS_PASSWORD` | Dynamic DNS (secret) | the domain's Dynamic DNS password; several domains: `example.com=PASSWORD;example.net=PASSWORD` |
| `NAMECHEAP_DDNS_HOSTS` | Dynamic DNS | the hosts kept at this network's address, comma separated: `home.example.com`, `@.example.com` (the domain itself), `*.example.com` |
| `NAMECHEAP_DDNS_MINUTES` | optional | minutes between Dynamic DNS checks, 1 to 1440 (5 unless set) |

The API needs the first two; Dynamic DNS needs its password and hosts. Either part alone is enough. The plugin keeps
no settings file and never shows a value: its status names the settings that are set.

## A write never loses a record

Namecheap's setHosts writes a domain's whole zone at once and deletes every record it is not given. So each change
reads the zone afresh, changes the one record and writes everything back, with the mail setting (EmailType: a domain
whose mail is at Proton keeps its MX, SPF, DKIM and DMARC records):

- **Refused, with nothing sent**, when what was read cannot be written back as it is: no mail setting in the answer,
  a CAA or SRV record (setHosts cannot take them back whole), a record turned off, a zone read back empty (never a
  misreading written over), a domain not on Namecheap's DNS; an MX record unless the mail setting is Custom MX.
- **Dynamic DNS hosts**: setHosts has no record type for an A + Dynamic DNS Record, so a write may turn them into
  plain A records that Dynamic DNS no longer updates. A write to a zone holding them is refused unless asked with
  `--accept-ddns-reset` (the hooks' `accept_ddns_reset`, which the refusal names: the platform's page asks it as a
  second confirmation); the result then says whether they kept it, and the dashboard turns it back on.
- **A backup before each write**: the zone as read, as JSON, in the platform's folder under `namecheap/backups/`
  (`LIMINAL_PLATFORM_DIR`, else the data folder's `platform/`). `backups` lists them; `restore` puts one back
  (the zone as it is is backed up first).
- **Checked after each write**: the zone read again; a record missing, one there that was not written, the mail
  setting changed, a Dynamic DNS host turned plain, each reported, with the command that puts the backup back.

Setting an A, AAAA, ALIAS, CNAME, MXE or URL record replaces the host's records of that type; a TXT, MX or NS record
is added beside the others. Removing names the record by its address when the host has several.

## Dynamic DNS

This network's public IPv4 address is asked of DNS (`myip.opendns.com` of OpenDNS's resolver, else Google's
`o-o.myaddr.l.google.com`, each asked by its IPv4 address), and each host's A record of its domain's own nameserver
(not a resolver's copy, which lags by its TTL). An update
(`https://dynamicdns.park-your-domain.com/update?host=...&domain=...&password=...&ip=...`, GET alone, as Namecheap's
knowledge base gives it) goes only when they differ; Update DNS now sends one for every host. When the address
cannot be found, an update goes without it (Namecheap then takes the address the request comes from) at most every
half hour; a failed update is tried again after half an hour. Namecheap's answer is not documented: it is read for
its error count, its errors, the address and Done, and shown shortened, without the password, when it cannot be.

## Valid, and the platform

The plugin is valid while some part set up works or has not been tried yet: the platform disables a plugin that is
not valid, which would stop Dynamic DNS, so an API trouble while Dynamic DNS works is said beside it, not taken for
the plugin's. With nothing set, it is not valid and names the variables. A part that failed is taken as untried a
quarter of an hour later (the platform attaches it again and it is tried again), or at once when its settings change.

## Its hooks

`present`, `status` (the summary, the facts, `tables`, `actions`, `forms`), `refresh()`, `domains()`, `hosts(domain)`,
`set_record(domain, host, rtype, address, ttl=None, mx=None, accept_ddns_reset=False)`,
`remove_record(domain, host, rtype, address=None, accept_ddns_reset=False)`, `availability(*names)`,
`check_names(names)` (the page's Check a name form, 0.3.6), `balance()`,
`ddns_update(force=True)`. A write's report: `said`, `lines` (its words), `ok`, `missing`, `unexpected`, `ddnsLost`,
`backup`, `restore`.

**The changes are asked only from the plugin's page** (`PAGE_ONLY_HOOKS`, 0.3.4): `set_record`, `remove_record` and
`ddns_update`. Another plugin's ask of one is refused, and over HTTP the platform refuses one unless its login shows
that you are at the page (liminal-libs 1.66.0 and liminal-platform 0.34.0 read the word; what is older than those asks
them as before). So is `availability(*names)` since 0.3.5: it buys nothing, yet it sends names of the asker's choosing
to Namecheap under your API key; and `check_names(names)`, the same ask from the page's form, since 0.3.6. `present` and `status` are asked by anyone. From 0.3.7 `refresh()` and every other read is asked only from the page too (`refresh`, `domains`, `hosts`, `balance`): each is made with the account's key. The plugin's own background (its reads, its Dynamic DNS checks) and its command
line call the code themselves: they are not asks. Since 0.3.8 a `status` another plugin asks (the MCP plugin's, for an
agent you granted it, or any plugin's through the app) holds none of what those reads return: no balance, no domain,
no zone's records, none of the page's tables, forms or actions, and a summary that names no domain or host; a `lists`
line says where they are. The page's status holds them all. Since 0.3.9 a status that names no one holds none of
them either: liminal-platform 0.42.2 names its page on `GET /api/machines/namecheap` when its login shows you there,
so a program on this PC reading that route gets what another plugin gets, and the command line names its page for
`status`. It needs liminal-libs 1.66.0 or newer, which names who asks: were that missing, no status would be its
page's. The platform's check rests on its login's word that your browser is signed in, and a local login signs
`secret` and `default` in with no password: it does not stop a program on this PC that signs itself in.

## From the command line

Its settings read from the environment (as this shell has them):

```
python -m plugin_platform_namecheap ip
python -m plugin_platform_namecheap status
python -m plugin_platform_namecheap domains
python -m plugin_platform_namecheap hosts example.com
python -m plugin_platform_namecheap set example.com home A 203.0.113.7 --ttl 300
python -m plugin_platform_namecheap set example.com @ TXT "google-site-verification=..."
python -m plugin_platform_namecheap remove example.com @ TXT "google-site-verification=..."
python -m plugin_platform_namecheap backups example.com
python -m plugin_platform_namecheap restore example.com <a backup's file>
python -m plugin_platform_namecheap check some-name.com another.net
python -m plugin_platform_namecheap balance
python -m plugin_platform_namecheap ddns [--now]
```

`--json` before the command prints the answer as JSON.

## Its API

What it attaches to, as its page shows it (plugin API 2.2: `apis.py`; Namecheap's pages refuse automated readers, so
they were read in a browser on 2026-11-11), each one's parts and calls, those the plugin uses first and the rest after:

- **Namecheap API**: the [introduction](https://www.namecheap.com/support/api/intro/), the
  [methods](https://www.namecheap.com/support/api/methods/) (all eight command groups and their 59 commands, each linked
  to its page, those that would charge the account marked as such; the plugin sends five, none of them), the
  [global parameters](https://www.namecheap.com/support/api/global-parameters/), the
  [error codes](https://www.namecheap.com/support/api/error-codes/) and the
  [API FAQ](https://www.namecheap.com/support/knowledgebase/article.aspx/9739/63/api-faq/) (its limits: 50 calls a
  minute, 700 an hour, 8,000 a day across the key).
- **Namecheap Dynamic DNS**: [the update over HTTPS](https://www.namecheap.com/support/knowledgebase/article.aspx/29/11/how-to-dynamically-update-the-hosts-ip-with-an-https-request/)
  and [a host for Dynamic DNS](https://www.namecheap.com/support/knowledgebase/article.aspx/43/11/how-do-i-set-up-a-host-for-dynamic-dns/).

`api_facts()` says what it already holds, asking nothing: the requests counted against the key, when the account was
read and what it held, the last trouble, each Dynamic DNS host's last result. `LIMINAL_VENDOR_PAGES=1 pytest
tests/test_apis.py` checks that every address on the cards still answers.

## Limits

Namecheap's API allows about 20 requests a minute (some reports say 50), 700 an hour and 8,000 a day per key; the
plugin keeps under the lower, waits up to 30 s for room and otherwise says so. A refresh reads at most 12 zones
(the rest: `hosts DOMAIN`).

## Install

```
pip install "plugin-platform-namecheap @ git+https://github.com/pcxmac-dev/plugin-platform-namecheap@main"
```

or, for the platform's preview, a checkout in the plugin directory (`LIMINAL_PLUGINS`). Its tests use stand-ins for
Namecheap and DNS alone (`python -m pytest`): none reaches Namecheap or the network.
