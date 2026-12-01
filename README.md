# BuyVM Speed Test: Four Looking Glass Endpoints, 100MB vs 1000MB Test Files, and How to Read the Numbers Before You Order

BuyVM's speed test is four separate looking glass pages, one per data center, and not one of them runs a test for you. Each page publishes a 100MB file, a 1000MB file and an iperf3 hostname; you pull the file or point iperf3 at the host, and the numbers that come back are yours to interpret. The four locations are Las Vegas, New York, Miami and Roost in Luxembourg, all run by Frantech Solutions, the company name that appears in the page titles and in the IP registry records behind the ranges.

Below are the exact endpoints for each city, which file answers which question, how to read the result without fooling yourself, and what the Slice plans cost once the network looks good.

> Short version: test the location your users sit closest to, not the one closest to you. For a single small site or a tunnel, the 1GB Slice 1024 at $3.50/month with 20GB SSD and unmetered bandwidth is the usual starting point; the 512MB Slice 512 runs $24/year. 👉 [Check the current Slice plans and order page](https://my.frantech.ca/aff.php?aff=7343)

## The four official BuyVM speed test endpoints

| Location | Public IPv4 | IPv4 (DDoS) | IPv6 | iperf3 host |
| --- | --- | --- | --- | --- |
| Las Vegas, Nevada, USA | 209.141.56.135 | 198.251.80.221 | 2605:6400:0020:0078::1 | speedtest.lv.buyvm.net |
| New York, New York, USA | 198.98.53.31 | 198.251.83.87 | 2605:6400:0010:0053::1 | speedtest.ny.buyvm.net |
| Miami, Florida, USA | 45.61.191.250 | 198.251.82.2 | 2605:6400:0040::250 | speedtest.mia.buyvm.net |
| Roost, Luxembourg | 104.244.76.191 | 198.251.89.251 | 2605:6400:0030:fdd5::1 | speedtest.lu.buyvm.net |

Every one of those hosts serves the same two files, 100MB.test and 1000MB.test, on the same hostname you use for iperf3. That is the entire published toolkit: two files, one test host, one address field. There is no in-browser speedometer, no stored results, no latency matrix between the four cities. Pages that promise "BuyVM speed test results" are usually generic broadband explainers with the brand name pasted into the title.

The DDoS column deserves a second look. Las Vegas, New York and Luxembourg each list the same Anycast address, 198.251.86.22, next to their own per-city DDoS IPv4. The Miami page lists only 198.251.82.2 and has no Anycast row at all. The pages don't say why, so if you specifically need the Anycast address on a Miami box, ask support before ordering instead of assuming it carries over.

IPv6 is split by city. The fourth block of the prefix changes with the location: 0020 for Las Vegas, 0010 for New York, 0040 for Miami, 0030 for Luxembourg. Testing IPv6 reachability with a single address tells you about one city only.

Each looking glass page also links to the information page and looking glass for the other three cities, so you can hop between them in one tab instead of going back to the main site.

## What the plans cost while you're testing

BuyVM sells its KVM line as "Slices", named after the RAM in megabytes. The three entry sizes:

| Plan | RAM / disk | Bandwidth | Price (USD) | Order |
| --- | --- | --- | --- | --- |
| Slice 512 | 512MB / 10GB SSD | unmetered | $24.00/year (about $2.00/mo) | [Order Slice 512](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 1024 | 1GB / 20GB SSD | unmetered | $3.50/mo | [Order Slice 1024](https://my.frantech.ca/aff.php?aff=7343) |
| Slice 2048 | 2GB / 40GB SSD | unmetered | $7.00/mo | [Order Slice 2048](https://my.frantech.ca/aff.php?aff=7343) |

Larger slices and block storage slabs sit on the same order page. Two add-ons are worth knowing before you compare totals: automatic backups cost 10% of the instance's base price, or $0.50/month on the 512MB and 1GB instances, and DDoS protection is $3/month per protected IP, with a 10Gbps variant at $10/month per IP. None of that is included in the sticker price.

Payment is accepted by card, PayPal, crypto and Alipay. The money-back window is three days on card and PayPal, and crypto and Alipay payments are listed as non-refundable, so check that on the order page before you pay. If you want a month to decide, buy monthly rather than annual. 👉 [Compare the Slice plans on the order page](https://my.frantech.ca/aff.php?aff=7343)

## Three ways to test, and what each one measures

**1. Pull the 100MB file in a browser.** Open the looking glass for the city you care about, grab 100MB.test (for example the one on speedtest.lv.buyvm.net), and watch the download. It finishes in a few seconds on a decent line. That makes it useful for time-to-first-byte and burst speed, and useless for anything that happens after the first few gigabytes. If a provider shapes you down after 2GB, a 100MB file will never show it.

**2. Pull the 1000MB file twice.** The longer file is where sustained throughput shows up. Run it once, let it finish, run it again immediately and compare. A first run that peaks and decays, or a second run noticeably slower than the first, tells you more than any single average.

**3. Run iperf3 against the published host.** The command is plain: `iperf3 -c speedtest.lv.buyvm.net`, swapping in ny, mia or lu for the other cities. Add `-P 4` to open four parallel streams and see whether a single stream or the path as a whole is the limit. iperf3 measures the network path between two points and nothing else. It will not tell you how fast the VPS disk is, how the CPU handles a WordPress install, or how the box behaves when a neighbour is compiling something.

Test from where your users are if you can. A run from your desk in Berlin against Las Vegas mostly measures your own transit and the ocean in between, which is fine if your visitors are also in Berlin, and misleading if they are in São Paulo.

## Reading the results without fooling yourself

**Mbps and MB/s are different units.** Browsers show megabytes per second, providers sell megabits. Multiply MB/s by 8: a download that settles at 12 MB/s is roughly 96 Mbps. Confusing the two is the most common reason someone concludes a gigabit port is "only 100Mbps".

**Ping is round-trip time, nothing more.** It says how long a small packet takes to get there and back. ICMP replies are often deprioritised on routers, so a ping that looks bad does not always mean TCP feels bad, and a ping that looks great says nothing about throughput on a congested evening.

**A single stream under-reports long-distance paths.** One TCP connection is limited by how much data can be in flight, which depends on latency. Between two continents, a single iperf3 stream can plateau well below the port speed while four parallel streams fill it. Browsers open several connections per download, so a browser result and a single-stream iperf3 result legitimately disagree.

**The test host is not your VPS.** These hosts exist to measure the path to that city. Your future server sits on the same network but on different hardware, possibly with a different upstream mix inside the data center.

**Time of day changes everything.** A test at 10am local time measures a different internet than the same test at 9pm. Run your measurements in your users' peak hours, and run them twice on different days before you draw a conclusion.

## Which location should you test first?

- **Las Vegas, Nevada** — the natural first test for visitors in western North America and for Asia-Pacific traffic, since transpacific routes land on the US west coast.
- **New York, New York** — US east coast users, and traffic heading onward to Europe from North America.
- **Miami, Florida** — Latin America, the Caribbean and the US southeast; it is the shortest hop from South America into the US.
- **Roost, Luxembourg** — European visitors. Roost sits in Mersch, in the centre of the country, which keeps latency low for Germany, France, Belgium and the Netherlands as well as Luxembourg itself.

If your audience is split between two regions, test both and compare the two results on the same evening rather than on different days. Then decide which group you are willing to serve slightly worse.

👉 [Order a Slice in the location you just tested](https://my.frantech.ca/aff.php?aff=7343)

## Mistakes that make the numbers meaningless

**Testing the wrong city because it is listed first.** The pages are identical in layout. Check the city name in the title before you start, especially if you have several tabs open.

**Reusing one IPv6 address across all four locations.** The prefixes differ per city. A failure on one address says nothing about the other three.

**Reading the "Your IP Address" field as server information.** It is your own outbound address, captured when the page loaded. It has nothing to do with the data center.

**Assuming the Anycast address is available everywhere.** It appears on three pages and not on Miami's. That is all the public pages say.

**Treating a good speed test as a promise about peak-hour performance.** These are point-to-point transfers to a host sitting in the same building as the network you would be buying. Evening congestion, your ISP's peering and the route your visitors take are all outside that measurement.

## Before you order

Match the plan to the job rather than to the biggest number you saw in a test:

- A tunnel, a DNS box, a single small site → **Slice 512** at $24/year is enough, and it is the cheapest way to keep a presence in a city you tested.
- A normal site with a database, a mail relay, a small app → **Slice 1024** at $3.50/month, 1GB RAM and 20GB SSD, is the sane default.
- Anything running a control panel, a heavier database or several services → **Slice 2048** at $7/month, and budget for the backup add-on at 10% of the base price.

Two things to confirm on the order page before you pay: whether the location you tested has stock in the size you want (test hosts exist regardless of VPS availability), and whether you are buying monthly or annually, because the three-day refund window applies to card and PayPal payments and not to crypto or Alipay. If you need DDoS filtering, add the $3/month per-IP option to the total rather than assuming it is bundled.

👉 [Check current Slice availability and pricing](https://my.frantech.ca/aff.php?aff=7343)
