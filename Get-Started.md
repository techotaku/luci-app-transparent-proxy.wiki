# Dependencies  

* Required packages:  
> * [iptables](https://lede-project.org/packages/pkgdata/iptables)  
> * [dnsmasq-full](https://lede-project.org/packages/pkgdata/dnsmasq-full)  
> * [ipset](https://lede-project.org/packages/pkgdata/ipset)  

* Choose one package for Proxy:  
> * shadowsocks (ss-redir)  
> * shadowsocksr (ssr-redir)  
> * v2ray (dokodemo)  
> * redsocks  

* Optional packages for UDP Relay:  
> * [iptables-mod-tproxy](https://lede-project.org/packages/pkgdata/iptables-mod-tproxy)  
> * [ip-full](https://lede-project.org/packages/pkgdata/ip-full)  

# Usage  
## Install and configure   
> 1. Choose your proxy, install and configure. For example, [V2Ray and ShadowsocksR](https://gist.github.com/techotaku/6bd6a8453b266aca1104775c1d5f945d).  
> 2. Download [this tool](https://github.com/techotaku/luci-app-transparent-proxy/releases/latest), install.   
> 3. In "General Setting" tab, fill in the listening port of your proxy, check "Enable",  check "UDP Relay" if necessary.  
> ![General Setting](https://user-images.githubusercontent.com/1948179/29078694-b34ee110-7c8d-11e7-88e0-e10054c7c137.png)  
> 4. **In "Access Control - Bypassed IP" option, fill in the IP addresses of REMOTE PROXY SERVERS. This step is very important, otherwise you will not be able to access network correctly.**  
> ![Bypassed IP](https://user-images.githubusercontent.com/1948179/29079185-0f1ee58e-7c8f-11e7-8c1c-d4bb27ba81b9.png)  

## China Route  
> The IP list of China. These addresses should be connected directly, other addresses will be proxied.  
> You can use this command to generate: `wget -O- 'http://ftp.apnic.net/apnic/stats/apnic/delegated-apnic-latest' | awk -F\| '/CN\|ipv4/ { printf("%s/%d\n", $4, 32-log($5)/log(2)) }' > /etc/chnroute.txt`.  
> The file path should be filled in "Access Control - Bypassed IP List".  
> ![Bypassed IP List](https://user-images.githubusercontent.com/1948179/29080353-21b57a02-7c92-11e7-97a6-a808a57b8364.png)  

## China List  
> Domain list for dnsmasq, includes domains in China, and foreign domains which deployed with China CDN. These domains also should not be proxied.  
> You can use [this script](https://github.com/cokebar/openwrt-scripts/raw/master/generate_dnsmasq_chinalist.sh "generate_dnsmasq_chinalist.sh") to generate: `generate_dnsmasq_chinalist.sh -d <your local ISP DNS server> -p 53 -s tp_spec_dst_bp -o /etc/dnsmasq.d/accelerated-domains.china.conf`.  
> We use ipset `tp_spec_dst_bp` to identify the domains which should be connected directly.  

## GFW List  
> Domain list for dnsmasq, includes domains blocked by GFW. These domains should be proxied.  
> You can use [this script](https://github.com/cokebar/gfwlist2dnsmasq/raw/master/gfwlist2dnsmasq.sh "gfwlist2dnsmasq.sh") to generate: `gfwlist2dnsmasq.sh -d <trusted DNS server> -p 53 -s tp_spec_dst_fw -o /etc/dnsmasq.d/dnsmasq_gfwlist.conf`.  
> We use ipset `tp_spec_dst_fw` to identify the domains which should be proxied.  
>   
> P.S. If you trusted DNS server is `127.0.0.1#53`, maybe you need this command `sed -i "/127\.0\.0\.1#53$/"d /etc/dnsmasq.d/dnsmasq_gfwlist.conf` to remove `server` lines.  
> P.S.2. **Trusted DNS server** is the key to against DNS spoofing. You can:  
> * Use trusted foreign DNS server, fill its address to "Access Control - Forwarded IP", and enable "UDP Relay".  
> * Use trusted foreign DNS server, fill its address to "Access Control - Forwarded IP", and ["DNS Forwardeder"](https://github.com/aa65535/openwrt-dns-forwarder).  
> * Host your own DNS server, you can refer to [google-https-dns](https://github.com/chenhw2/google-https-dns).  