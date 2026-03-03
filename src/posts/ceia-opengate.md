---
title: "CEIA's OPENGATE (TODO title)"
date: "2026-03-05"
excerpt: "TODO excerpt"
tags: ["rev", "research"]
---

You've seen these things around, right?

![<](/static/posts/ceia/installed.jpg)

CEIA markets them as "A Groundbreaking Weapons Detection System" and as having "Extreme Transit Flow or Throughput, with Near Zero Nuisance Alarms". If you've had these weapons detectors installed in your workplace, school, or otherwise in somewhere where you have to deal with them every day, you realize that, in fact, they do not function as advertised and instead cause many, many nuisance alarms. 

## AES "Encryption"

The first thing that I saw as I started poking aroud was this:

```cs
		// Token: 0x06000D27 RID: 3367 RVA: 0x00096C8C File Offset: 0x00094E8C
		public static string GetDeviceRecoveryPassword()
		{
			string text = "WdeGOOHW/nRruoSBmeIFyA==";
			try
			{
				text = new AESEncryption(Utils.GetPassKeyAES()).DecryptString(text);
			}
			catch (Exception)
			{
			}
			return text;
		}

		// Token: 0x06000D28 RID: 3368 RVA: 0x00096CC8 File Offset: 0x00094EC8
		public static string GetHandshakePrivateKey()
		{
			string text = "C2zwjM72H4Pf6LI1bdwFeQ==";
			try
			{
				text = new AESEncryption(Utils.GetPassKeyAES()).DecryptString(text);
			}
			catch (Exception)
			{
			}
			return text;
		}
```

This is a deeply horrifying piece of code, honestly. But let's just break this down and deobfuscate a bit. `GetPassKeyAES` is this:

```cs
		public static string GetPassKeyAES()
		{
			return StringCompression.Decompress("c3b1dNTzD3D103N3DHFVBgA=");
		}
```

Decompressing this with a basic `deflate` stream gives `CEIA.OPEN.GATE#` - this is the AES key. Now, just reimplementing that `AESEncryption` logic in Python:

```py
import hashlib
import base64
from Crypto.Cipher import AES
from Crypto.Util.Padding import unpad

secret_key = "CEIA.OPEN.GATE#"
hash_bytes = hashlib.sha512(secret_key.encode('utf-8')).digest()
b64_hash = base64.b64encode(hash_bytes).decode('utf-8')
text = b64_hash[:32]

key = text.encode('utf-8')[:16]
iv = key[::-1]

def decrypt(encrypted: str) -> str:
    encrypted_bytes = base64.b64decode(encrypted)
    cipher = AES.new(key, AES.MODE_ECB)
    decrypted = unpad(cipher.decrypt(encrypted_bytes), 16)
    return decrypted

print(decrypt("WdeGOOHW/nRruoSBmeIFyA=="))
print(decrypt("C2zwjM72H4Pf6LI1bdwFeQ=="))
```

This outputs:

```txt
b'RECOVPASS'
b'F2C8E160D0'
```

## Firmware Updates

So far, we've been looking at the client app - but looking at the code and internals of the server app would likely yield more useful insights. So, let's do that! First, we can see that all firmware updates are fetched through `CEIAOPENGATE.Helpers.Fota` (Firmware Over-the-Air), specifically in the `CheckFOTAUpdate` method:

```cs
	public static async Task<(DataTable table, string errorMsg)> CheckFOTAUpdate(string sn, string pv, string fin, string snc)
	{
		string errorMsg = "";
		DataTable table = new DataTable();
		try
		{
			using HttpClient client = new HttpClient
			{
				BaseAddress = new Uri("https://fota.netidanywhere.com/api/")
			};
			string requestUri = $"og/app/deployments?serial={HttpUtility.UrlEncode(sn)}&pv={HttpUtility.UrlEncode(pv)}&fin={HttpUtility.UrlEncode(fin)}&snc={HttpUtility.UrlEncode(snc)}";
			HttpResponseMessage httpResponseMessage = await client.GetAsync(requestUri).ConfigureAwait(continueOnCapturedContext: false);
			if (httpResponseMessage.IsSuccessStatusCode)
			{
				DataTable dataTable = JsonConvert.DeserializeObject<DataTable>(await httpResponseMessage.Content.ReadAsStringAsync().ConfigureAwait(continueOnCapturedContext: false));
				if (dataTable != null)
				{
					table = dataTable.Copy();
				}
			}
			else
			{
				errorMsg = httpResponseMessage.ToString();
			}
		}
		catch (Exception ex)
		{
			errorMsg = ex.Message;
		}
		return (table: table, errorMsg: errorMsg);
	}
```

Basically, this constructs a URL to request a list of firmware update images from an API (`https://fota.netidanywhere.com/api/`), following:

```txt
https://fota.netidanywhere.com/api/og/app/deployments?serial={sn}&pv={pv}&fin={fin}&snc={snc}
```

Four parameters - definitely an interesting challenge. First, `{sn}` is pretty obvious - it's the serial number of the device. `{pv}` is the protocol version, `{fin}` is the version of the installed version, and `{snc}` is some sort of odd challenge to verify that this request is coming from a legitimate device. Presumably, `SNC` stands for Serial Number Checksum.


<!-- 

- CEIAOPENGATE.Helpers.Fota (for firmware ota)
 -->

