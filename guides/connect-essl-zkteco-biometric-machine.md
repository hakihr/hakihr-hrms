# How to connect an eSSL or ZKTeco biometric machine to cloud attendance software

Many eSSL and ZKTeco attendance machines can send punches to a web server by themselves. This is called **ADMS**, **push** or **cloud server** mode. With it you need no computer beside the machine, no USB drive and no fixed public IP address.

These steps work for any attendance software that accepts ADMS. The last part shows HakiHR.

## Before you start

- [ ] The machine has a network port or Wi-Fi.
- [ ] Its menu has **Cloud Server Setting** or **ADMS**. If not, ask the seller whether your model or its firmware supports push.
- [ ] You know the machine's admin login.
- [ ] You have the **server address** and **port** from your attendance software.
- [ ] You have the machine's **serial number** (Menu → System Info → Device Info, or the sticker on the back).

## Step 1: Put the machine on the internet

1. Open **Menu → Comm. → Ethernet** (or **Wi-Fi**).
2. Turn on **DHCP**, or type an IP address, subnet mask and gateway from your network.
3. Set a **DNS** server. Without DNS, a server name such as `example.com` cannot be found. This is the step most often missed.

## Step 2: Type the server address

Open **Menu → Comm. → Cloud Server Setting**. On some models it is called **ADMS**.

| Setting | Value |
| --- | --- |
| Server mode | ADMS |
| Enable domain name | **On** for a name, **Off** for an IP address |
| Server address | From your software, without a path after it |
| Server port | From your software |
| Proxy server | Off, unless your office network needs one |
| HTTPS | As your software says; older machines do not have it |

Save, and restart the machine if it does not connect in a few minutes.

## Step 3: Check the connection

A cloud or server icon on the machine's screen shows the connection. Then punch once and look for it in your software.

## Step 4: Match people to their numbers

The machine sends a **user ID**, not a name. In your software, give each employee the same number they are enrolled under on the machine.

## If it does not work

| What you see | Try |
| --- | --- |
| No connection at all | Check the cable or Wi-Fi, gateway and DNS. Try another network, such as a phone hotspot |
| A domain name cannot be typed | Turn on "Enable domain name" first |
| Connected, but no punches | Check the serial number in your software |
| Punches at the wrong time | Check the date, time and time zone on the machine |
| Punches without a name | The person's number is not matched yet |
| It worked, then stopped | The office changed its router, Wi-Fi password or firewall |

## In HakiHR

1. Open **Time Rules → Punching** and add the machine with its serial number.
2. Say what it is: an entry machine, an exit machine, one with an in/out keypad, or one shared machine.
3. Open **Setup** and copy the address and port into the machine.
4. Under **People**, type each person's machine number.
5. Choose what a punch does: only record it, start the clock, or let the web clock start.

You need the Growth plan or higher. Growth connects 2 machines and Business 10.

## Questions

**Do fingerprints go to the cloud?** Attendance software needs only the user ID and the time. Ask your vendor what theirs keeps.

**Do I need a static IP?** No. The machine calls the server, not the other way round.

**What if the internet is down?** Machines usually keep punches in memory and send them later. Check this with yours.

**Can other brands be used?** Yes, if they support ADMS or if their software can send punches to a web address.

---

More: [Attendance management software](../features/attendance-management.md) · [HR terms](hr-glossary.md) · [Time rules help](https://hakihr.in/help/people-time-rules) · [All guides](../README.md#free-guides)

eSSL and ZKTeco are names of their owners. Menu names differ between models.
