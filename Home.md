# Welcome to CloudFlare.Dns

![CloudFlare.Dns](https://raw.githubusercontent.com/ljchuello/CloudFlare.Dns/master/icon_128.png)

A C#/.NET library makes it easy to manage DNS records on the Cloudflare platform. This library is a valuable tool for managing DNS records in various contexts and applications

# **Getting started**
The first thing to do is to install the library via [NuGet Package](https://www.nuget.org/packages/CloudFlare.Dns/)

```
PM> Install-Package CloudFlare.Dns
```

```csharp
// Set token
HetznerDotNet.ApiCore.ApiToken = "UltraPrivateSecretKeyCloudFlare";
```

# Example

Once the API key is assigned, you can start making API calls (you only need to set the API key once) as per your need.

```csharp
// Variables
string xAuthKey = "UltraPrivateSecretKeyHetzner"; // Global API Key
string xAuthEmail = "lalolanda@gmail.com"; // Domain owner email in cloudflare
string zoneIdentifier = "Domain identifier"; // Domain identifier

// Client
CloudFlareDnsClient cloudFlareDnsClient = new CloudFlareDnsClient(xAuthKey, xAuthEmail, zoneIdentifier);

// Create record ipv4; with proxied with cloudflare and TTL in 60 seg / 1 min
Record record01 = await cloudFlareDnsClient.Record.Create("test-01.deployrise.com", "8.8.8.8", false, RecordType.A, 60, comment: "This commentary it's optional");
```