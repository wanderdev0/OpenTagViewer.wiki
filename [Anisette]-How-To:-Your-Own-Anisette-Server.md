# Host Your Own Anisette Server

> [!WARNING]
> **The usual Anisette servers no longer work for new sign-ins.** The servers below run Apple's **Android** code, so Apple sees an Android machine. Since October 2026 Apple only gives the Find My token to sign-ins from a **Mac or an iPhone**: through one of these servers you can sign in, but your tags' locations will not load.
>
> A server would have to produce **macOS** Anisette data instead: a real Mac using its own Apple code (AOSKit), or Apple's macOS CoreADI running under emulation, which is what the app's default **On this device** does on your phone. The token Apple gives is also tied to that one machine, so the server has to keep being the same machine for every request.
>
> We don't know of a ready-made server that does this yet, and haven't tested any. Unless you have one, use **On this device**. See [Anisette Overview](https://github.com/parawanderer/OpenTagViewer/wiki/%5BAnisette%5D-Overview).

The rest of this page is kept for sessions that were already working through a server, and in case such a server appears.

Many approaches are possible to do this. This wiki page documents one possible approach.

At the end of the day you want to run one of these servers:

- [omnisette-server](https://github.com/sidestore/omnisette-server)
- [anisette-v3-server](https://github.com/dadoum/anisette-v3-server)

See also:

- [macless-haystack README](https://github.com/dchristl/macless-haystack?tab=readme-ov-file#server-setup) on hosting this server
- [SideStore's docs on hosting a custom Anisette Server](https://docs.sidestore.io/docs/advanced/anisette/)
- [this project's README](https://github.com/SideStore/anisette-servers?tab=readme-ov-file#adding-your-own-anisette-server) and this project


### Changing to Custom Anisette Server

This is quite simple. Simply enter your custom server's base URL through any of the methods described in [this page](https://github.com/parawanderer/OpenTagViewer/wiki/%5BAnisette%5D-How-To:-Change-Anisette-Server).




## 🆓 Cloud Hosting - [Oracle Cloud](https://www.oracle.com/cloud/free/)

This is the approach I used in my testing. This is a free solution insofar as Oracle Cloud gives out permanent free VPS instances. I don't believe any other cloud providers are currently this generous.

However, note that a credit card is required for this solution, as you have to authenticate using a credit card during the account registration process there.


**Steps:**

1. Created a (free) UBUNTU VPS instance @ Oracle and gave it a public IPv4 IP
    - VPS specs in my test:
        - OS: `Ubuntu 24.04 Minimal`
        - Memory (GB): `1`
        - vCPUs: `1/2` (Oracle has a weird definition for this, technically I got `1 OCPU` but they claim this is teh same as `2` vCPUs. More [here](https://blogs.oracle.com/cloud-infrastructure/post/vcpu-and-ocpu-pricing-information))
        - Disk: `df -h` says `45GB` (this is probably a HDD, in the UI it is "Block Storage only". This is whatever the default free option is)

2. (Optional) Pointed a subdomain at it (Setup a new DNS `A` record to the VPS).
    - I personally use [Cloudflare's Nameservers/DNS manager](https://developers.cloudflare.com/dns/manage-dns-records/how-to/create-dns-records/) because I set this up ages ago. I think you can still use this for free these days.
3. Installed docker on the VPS (follow [this](https://docs.docker.com/engine/install/ubuntu/) official guide up until the `Hello World` test)
4. Follow the "[Server Setup](https://github.com/dchristl/macless-haystack?tab=readme-ov-file#server-setup)" step from the [macless-haystack project](https://github.com/dchristl/macless-haystack?tab=readme-ov-file#server-setup)
    1. Setup a new docker network:
        ```bash
        sudo docker network create mh-network
        ```
    2. Setup the server, mapping the port to your custom port (I chose to expose the server on port `3000` during my testing, feel free to set a different `PORT=<yourport>` value):
        ```bash
        PORT=3000
        sudo docker run -d --restart always \
            --name anisette \
            -p $PORT:6969 \
            --volume anisette-v3_data:/home/Alcoholic/.config/anisette-v3 \
            --network mh-network \
            dadoum/anisette-v3-server
        ```
        If you need HTTP**S**/SSL/TLS, I would suggest making use of Nginx + Certbot. I personally used [their `Nginx + Linux (snap)` setup guide](https://certbot.eff.org/instructions?ws=nginx&os=ubuntufocal).