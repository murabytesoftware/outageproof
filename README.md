# OutageProof

Document every internet outage with exact times - proof you can hand to your provider.

OutageProof sits in the background and checks your connection every few seconds against three independent servers. An outage is only recorded when ALL of them fail, so a single server hiccup is never counted. Every failure is logged with its exact start time and length, and a check of your local router tells you whether the problem was on your side or the provider's.

- Live status light, outage counter, total downtime and longest outage
- Log of every outage: start, end, length, local-network status
- One-click PDF report to attach to a provider complaint
- Adjustable check interval and minimum outage length
- Local monitoring: no account, no uploads; only license activation needs an internet connection

## Download

Get `OutageProof-x.y.z-win-x64.zip` from the latest release, unzip anywhere, and run `OutageProof.exe`.

## Requirements

Windows 10 or 11, 64-bit.

## License

Monitoring and the live log are free. PDF report export requires a one-time license from [Gumroad](https://murabyte.gumroad.com/l/outageproof); the key is emailed automatically after checkout and activates one computer (bound to its Machine ID).

## Privacy

OutageProof connects to the public servers you configure (default: Cloudflare, Google, Quad9) to test connectivity, and to Gumroad to activate and verify your license. Nothing else is sent anywhere.

## Support

Message us through Gumroad. To move a license to a new computer, include your Machine ID (shown in the activation dialog).
