A "DNS record" is an entry in a DNS database that associates specific information with a domain name. These records help translate human-readable domain names into machine-usable IP addresses. There are different types of DNS records, such as A, CNAME, MX, TXT, among others, each serving a specific purpose. For example, A records are used to associate a domain name with an IP address, while MX records are used to manage email delivery. DNS records are essential for the operation of the Internet and web browsing

## Get All

This gives us a list of the DNS records

```csharp
// Client
CloudFlareDnsClient cloudFlareDnsClient = new CloudFlareDnsClient(xAuthKey, xAuthEmail, zoneIdentifier);

// Get
List<Record> listRecords = await cloudFlareDnsClient.Record.Get();
```