# Parking networks

The nameservers and networks (ASNs) that HostSherlock attributes to companies
that park or sell domains. A parked domain shows ads or a "for sale" page
instead of a site of its own.

This repository is generated from the lists in HostSherlock's code. Nobody
edits it by hand: a network added to those lists appears here with the next
export.

## What's in here

| File | Contents |
|------|----------|
| [nameserver-patterns.csv](nameserver-patterns.csv) | 20 nameserver patterns. A domain matches when one of its nameserver hostnames contains a pattern, compared in lowercase. `sedoparking` matches `ns1.sedoparking.com`. |
| [asns.csv](asns.csv) | 5 networks (ASNs) run by parking companies, with the company behind each. A domain matches when its A or AAAA record points into one of them. |
| [parked-domain-spoofing.csv](parked-domain-spoofing.csv) | Totals from the report [Parked Domains: How Many Can Be Forged as a Sender](https://www.hostsherlock.com/resources/parked_domain_spoofing), snapshot of 2026-12-08: 55,595 parked domains and how many of them have each record that stops others sending mail in their name. Totals only, no domain names. |

The networks in `asns.csv`:

| ASN | Network |
|-----|---------|
| AS395082 | Bodis |
| AS47846 | Sedo |
| AS61969 | Team Internet (ParkingCrew / DAN) |
| AS133618 | Above.com / Trellian |
| AS40034 | Confluence Networks (Voodoo) |

## Method and limits

- **Only facts a parking page cannot hide.** A parking network can show our
  crawler a different page than a visitor gets, but it cannot hide where a
  domain's nameservers and A record point. That is why only nameservers and
  ASNs are listed here. What the parking pages look like is not published: a
  network can change its page in a day.
- **A match is evidence, not a verdict.** Whether HostSherlock reports a domain
  as parked is decided by its detection, not by these lists. A match on them is
  shown next to that decision as evidence, and only for a domain already
  reported as parked.
- **Hosting companies that also park domains are left out.** Registrars and
  hosts that park their customers' unused domains next to live sites (GoDaddy,
  Namecheap, Cloudflare) are not in `asns.csv`, because a domain on their
  networks is usually not parked.
- **The lists are incomplete.** They hold the networks we have confirmed. If
  you know one we miss, please report it.

## Report a parking network

Open an issue with the [report a parking network](https://github.com/Emailsherlock1/parking-networks/issues/new?template=report-parking-network.yml)
form. It asks for three example domains and what they share: a nameserver, a
network, or the page they send visitors to.

We check the example domains with the same review we use for networks we find
ourselves. If they hold and the network has a nameserver or ASN of its own, that
goes into the lists and appears here with the next export. A network we can
only tell by the page it sends visitors to does not fit these lists, which hold
no redirect targets. Either way, the issue gets an answer with the reason.

## Using the data

The parked-domain lookup in the HostSherlock API (`GET /v1/domains/{domain}/parking`,
see the [API reference](https://www.hostsherlock.com/api/docs)) reads these lists for the nameserver
and ASN entries in its `signals` field, and for its `network` field when the
network comes from the ASN list. Its other signals and network names come from
detection rules we keep internal.

The totals are also available as a [CSV download](https://www.hostsherlock.com/resources/parked_domain_spoofing.csv) next to the
report.

## License

[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), see [LICENSE](LICENSE).
Please credit "HostSherlock" with a link to this repository.
