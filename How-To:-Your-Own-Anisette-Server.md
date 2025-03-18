# Host Your Own Anisette Server

Many approaches are possible to do this. This wiki page documents one possible approach.

At the end of the day you want to run one of these servers:

- [omnisette-server](https://github.com/sidestore/omnisette-server)
- [anisette-v3-server](https://github.com/dadoum/anisette-v3-server)

See also:

- [macless-haystack README](https://github.com/dchristl/macless-haystack?tab=readme-ov-file#server-setup) on hosting this server
- [SideStore's docs on hosting a custom Anisette Server](https://docs.sidestore.io/docs/advanced/anisette/)
- [this project's README](https://github.com/SideStore/anisette-servers?tab=readme-ov-file#adding-your-own-anisette-server) and this project


### How to use Custom Anisette Server in-app

You can enter a custom Anisette Server URL in the app right after it is opened for the first time, or by going through the settings and re-doing the authentication process:

<details>

<summary>During Initial Login</summary>

After already having logged in, you can change your Anisette Server via the Settings page.


| Step 1  | Step 2 | Step 3 |
| ------------- | ------------- | ------------- |
| ![screenshot_change_anisette_url_1](https://github.com/user-attachments/assets/5c74f826-e2fd-4253-93a1-c370e0e48401) | ![screenshot_change_anisette_url_2](https://github.com/user-attachments/assets/fdabc1bc-f79b-4ae9-8011-5d0053a07471) | ![screenshot_change_anisette_url_3](https://github.com/user-attachments/assets/7c628920-431a-4f0e-aaee-be3cff047353) |


</details>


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

2. Pointed a subdomain at it (Setup a new DNS `A` record to the VPS).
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