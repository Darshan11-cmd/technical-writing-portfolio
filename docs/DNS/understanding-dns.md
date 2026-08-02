# Understanding DNS (Domain Name System)

> **Audience:** Beginners, website owners, and anyone starting to learn how DNS works.

---

## What is DNS?

The **Domain Name System (DNS)** is often referred to as the Internet's phonebook.

Every website on the Internet is hosted on a server that has its own unique IP address. Since remembering numbers isn't practical, DNS translates an easy-to-read domain name (such as `example.com`) into the IP address of the server where the website is hosted.

Without DNS, users would have to enter an IP address every time they wanted to visit a website.

---

## Why is DNS important?

Whenever you open a website, send an email, or connect a domain to a hosting provider, DNS works behind the scenes to direct your request to the correct destination.

A properly configured DNS setup helps ensure that:

- Websites load correctly
- Emails are delivered to the correct mail server
- Subdomains work as expected
- Third-party services can verify your domain ownership

Although users rarely notice it, DNS is one of the most important services that keeps the Internet functioning smoothly.

---

## How does DNS work?

A simplified DNS lookup process looks like this:

```text
You enter example.com
          >
Your browser requests the IP address
          >
A DNS resolver looks for the answer
          >
The request reaches the domain's nameservers
          >
The nameservers return the required DNS record
          >
The browser connects to the hosting server
          >
The website loads
```

This entire process usually happens within a few milliseconds.

---

## Domain Name

A **domain name** is the address people type into a browser to visit a website.

Example:

```text
example.com
```

Think of it as a contact name saved on your phone instead of remembering someone's phone number.

---

## IP Address

Every hosting server connected to the Internet has an IP address.

Example:

```text
192.0.2.10
```

DNS simply helps your browser find this IP address whenever someone visits your domain.

---

## What are Nameservers?

Nameservers tell the Internet **where your domain's DNS records are stored**.

For example:

```text
ns1.hostingprovider.com
ns2.hostingprovider.com
```

Whenever someone visits your domain, the Internet first checks these nameservers to determine which DNS records should be used.

---

## What are DNS Records?

DNS records contain the actual information that tells different Internet services how your domain should behave.

Some common record types are shown below.

| Record | Purpose |
|---------|---------|
| A | Connects a domain to an IPv4 address |
| AAAA | Connects a domain to an IPv6 address |
| CNAME | Creates an alias for another hostname |
| MX | Directs email to the correct mail server |
| TXT | Stores verification and email authentication records (SPF, DKIM, etc.) |
| NS | Specifies the authoritative nameservers |

Each record has a specific purpose, and together they control how your website, email, and other services function.

---

## Nameservers vs DNS Records

One of the most common misconceptions is that nameservers and DNS records are the same.

They are not.

A simple way to understand the difference is:

```text
Domain
      >
Nameservers
      >
DNS Zone
      >
DNS Records
      ├── A Record
      ├── MX Record
      ├── TXT Record
      └── CNAME Record
```

- **Nameservers** tell the Internet *where* the DNS records are located.
- **DNS records** define *how* your website, email, and other services work.

---

## What happens when nameservers are changed?

This is one of the most common situations encountered in web hosting support.

Suppose your domain is currently using Hosting Provider A.

```text
Domain
      >
Old Nameservers
      >
Existing DNS Records
      >
Website and Email Working
```

If you change your domain to use Hosting Provider B's nameservers, the domain will begin looking for DNS records at the new provider.

```text
Domain
      >
New Nameservers
      >
New DNS Zone
```

The important thing to remember is:

> **Changing nameservers does not automatically copy your existing DNS records to the new DNS provider.**

If the required records are not recreated, services such as websites or email may temporarily stop working until the correct records are added.

---

## DNS Propagation

Whenever DNS changes are made, they are not reflected across the Internet immediately.

This delay is known as **DNS propagation**.

Typical propagation times are:

| Change | Expected Time |
|---------|---------------|
| Updating DNS records | 30–60 minutes |
| Changing nameservers | 24–48 hours |

In some cases, nameserver changes may take slightly longer depending on DNS caching by Internet Service Providers (ISPs).

Unfortunately, propagation cannot be manually sped up. It completes automatically as cached DNS information expires across different networks.

---

## Useful Tools for DNS Troubleshooting

The following online tools can help verify DNS configuration, monitor propagation, and troubleshoot common DNS-related issues.

### WHOIS Lookup

A WHOIS lookup allows you to view public information about a domain, including its registrar and the authoritative nameservers currently assigned to it.

**Common use cases:**

- Verify the domain registrar
- Check the current nameservers
- Confirm whether a nameserver update has been applied
- View basic domain registration details

**Example:**

https://www.whois.com/whois/

> **Tip:** If you recently changed your domain's nameservers, a WHOIS lookup is one of the quickest ways to verify whether the new nameservers have been published.

---

### DNS Propagation Checker

DNS propagation checkers query DNS servers from different locations around the world to determine whether your DNS changes have propagated successfully.

**Common use cases:**

- Verify A record propagation
- Check MX records
- Monitor CNAME or TXT record updates
- Confirm nameserver propagation globally

**Example:**

https://www.whatsmydns.net/

> **Note:** Different locations may display different results until DNS propagation is complete.

---

### MXToolbox

MXToolbox provides a collection of diagnostic tools for DNS, email, and domain health checks.

Besides checking DNS records, it is widely used for troubleshooting email-related issues.

**Common use cases:**

- Check MX records
- Verify SPF records
- Verify DKIM records
- Check DMARC configuration
- Perform DNS lookups
- Troubleshoot email delivery issues

**Example:**

https://mxtoolbox.com/

> **Tip:** If a website is working but emails are failing, MXToolbox is often one of the first tools worth checking.
---

## Summary

DNS is responsible for translating human-friendly domain names into server IP addresses, allowing users to access websites without remembering numerical addresses.

Understanding the relationship between domains, nameservers, DNS records, IP addresses, and DNS propagation makes it much easier to troubleshoot common website and email issues.

Whether you're managing a personal website or supporting customers in a hosting environment, having a solid understanding of these DNS fundamentals will help you diagnose problems more effectively.

---

## What's Next?

This guide covered the fundamental concepts of DNS, including domain names, IP addresses, nameservers, DNS records, and DNS propagation.

Understanding these basics provides a solid foundation for troubleshooting common website and email issues in a hosting environment.

In the upcoming guides, we'll explore topics in greater detail, including:

- Understanding different DNS record types (A, AAAA, CNAME, MX, TXT, NS, SRV, CAA, and more)
- How nameservers work and how they differ from DNS records
- What personal (private) nameservers are and when they are used
- DNS Time to Live (TTL) and its impact on propagation
- Common DNS troubleshooting scenarios and best practices
- Real-world DNS issues frequently encountered in web hosting support

By the end of this series, you'll have a practical understanding of how DNS works and how to diagnose many common DNS-related issues.