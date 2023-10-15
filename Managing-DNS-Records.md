A "DNS record" is an entry in a DNS database that associates specific information with a domain name. These records help translate human-readable domain names into machine-usable IP addresses. There are different types of DNS records, such as A, CNAME, MX, TXT, among others, each serving a specific purpose. For example, A records are used to associate a domain name with an IP address, while MX records are used to manage email delivery. DNS records are essential for the operation of the Internet and web browsing

## Get All

This gives us a list of the DNS records

```csharp
// Client
CloudFlareDnsClient cloudFlareDnsClient = new CloudFlareDnsClient(xAuthKey, xAuthEmail, zoneIdentifier);

// Get
List<Record> listRecords = await cloudFlareDnsClient.Record.Get();
```

## Get One

This returns a DNS record, and in the event that it doesn't exist, it will return an empty object

```csharp
// Client
CloudFlareDnsClient cloudFlareDnsClient = new CloudFlareDnsClient(xAuthKey, xAuthEmail, zoneIdentifier);

// Get
Record record = await cloudFlareDnsClient.Record.Get("d112be0dbe9b8645b101170a97ea4116");
```

## Create a DNS record

With this function, we will be able to create a DNS record. Once executed, it will return the DNS record in the form of an object.

```csharp
// Client
CloudFlareDnsClient cloudFlareDnsClient = new CloudFlareDnsClient(xAuthKey, xAuthEmail, zoneIdentifier);

// New record dns
Record record = await cloudFlareDnsClient.Record.Create(
    "subdomain.entecprois.com", // The DNS name used for querying in the domain 
    "8.8.8.8", // The destination of the DNS record
    true, // Proxy status | Indicates whether the content will go through Cloudflare or not
    RecordType.A, // Type of DNS record
    120, // In seconds, specify the TTL (Time to Live)
    comment: "Example to create"); // Comment, this parameter is optional
```

## Edit a DNS record

With this function, we will be able to edit a DNS record. Once executed, it will return the DNS record in the form of an object.

We can change all the properties of the DNS record and even make it something entirely different. Naturally, when modifying, the DNS record ID will remain the same

```csharp
// Client
CloudFlareDnsClient cloudFlareDnsClient = new CloudFlareDnsClient(xAuthKey, xAuthEmail, zoneIdentifier);

// We obtain any zone
Record record = await cloudFlareDnsClient.Record.Get("11e3cb78acc790d44e0bc29ec7f279d2");

// We change some of its fields
record.Name = "change-subdomain.entecprois.com";
record.Content = "google.com";
record.Type = RecordType.CNAME;
record.Proxied = false;
record.Ttl = 60;
record.Comment = "Example of how to edit a DNS record";

// We send for editing, and we receive the response in the form of an object.
record = await cloudFlareDnsClient.Record.Update(record);
```

## Delete a DNS record

The method that deletes a DNS record. This method does not return anything, in case of an error, it will throw an exception

```csharp
// Client
CloudFlareDnsClient cloudFlareDnsClient = new CloudFlareDnsClient(xAuthKey, xAuthEmail, zoneIdentifier);

// We obtain any zone
Record record = await cloudFlareDnsClient.Record.Get("11e3cb78acc790d44e0bc29ec7f279d2");

// It is deleted by passing the complete object as a parameter
await cloudFlareDnsClient.Record.Delete(record.Id);

// It can also be deleted by passing only the ID as a parameter
await cloudFlareDnsClient.Record.Delete(record.Id);
```