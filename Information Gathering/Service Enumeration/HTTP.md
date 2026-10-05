# HTTP/S/80/443 (TCP)  

## Questions to ask yourself
  *  What web technologies comprise the software stack?
  *  Any weird HTML, JS, links, comments, etc. in the page source?
  *  What HTTP methods are available?
  *  Any writable WebDAV shares appear to be frequently opened?
      *  Consider setting a [trap to coerce authentication](https://www.ired.team/offensive-security/initial-access/t1187-forced-authentication)

## Things to remember
  *  Interact with and browse the site as a normal user
  *  Reverse proxy configurations may route traffic between multiple backends
  *  Research CVEs for all web stack components
  *  Review HTML/JS sources for each page
      *  Values of input fields in the HTML source can expose parameters
      *  Use browser `Inspector` tools to view [DOM](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model) based page contents
  *  Pass all traffic through Burp proxy and review while browsing
      *  Look for interesting GET/POST parameters, cookies, etc.
      *  Try different HTTP methods for any interesting requests

## Useful tools
  *  [`Burpsuite`](https://portswigger.net/burp/communitydownload) for manipulating web requests
  *  [`FoxyProxy`](https://getfoxyproxy.org/) for switching between proxies while browsing
  *  [`curl`](https://curl.se/) for quickly grabbing HTTP response headers
  *  [`nmap`](https://nmap.org/)/[`nikto`](https://github.com/sullo/nikto)/[`nuclei`](https://github.com/projectdiscovery/nuclei)/[`httpx`](https://github.com/projectdiscovery/httpx) for various web server scanning
  *  [`katana`](https://github.com/projectdiscovery/katana) for crawling/spidering web apps  
  *  [`gobuster`](https://github.com/OJ/gobuster)/[`dirsearch`](https://github.com/maurosoria/dirsearch) for bruteforce discovery of various domains and resources
      *  `dirsearch` release `0.4.3` from Kali repos may be preferable
      *  `dirsearch` release `0.5.0` introduces [auto-calibration mechanisms](https://github.com/maurosoria/dirsearch/blob/master/lib/core/fuzzer.py#L51) which may produce false-negatives
  *  [`wfuzz`](https://www.edge-security.com/wfuzz.php) for web fuzzing/discovery
  *  [`seclists`](https://github.com/danielmiessler/SecLists) for various fuzzing/discovery wordlists
  *  [`davtest`](https://github.com/cldrn/davtest) and [`cadaver`](https://github.com/notroj/cadaver) for testing/interacting with WebDAV file shares
  *  [`wpscan`](https://wpscan.com/)/[`droopescan`](https://github.com/SamJoan/droopescan) for scanning respective CMSes

## Browsing through a proxy
  *  Burp browser provides a clean browsing environment for testing traffic
  *  Some sites may require JS or other resources from the internet to render properly
      *  Configure pattern matching when using `FoxyProxy` to only proxy certain URLs

## Generic web server scanning
  *  Scan web servers to gather protocols, SSL/TLS certificates, web stack information, content, CVEs
      * `httpx` for differentiating HTTP/HTTPS services and TLS grabbing
      * `nmap` has several [HTTP scripts](https://nmap.org/search/?q=http)
      * `nikto` parses web stack info from several response headers/web content
      * `nuclei` has tons of templates for web stack detection, header checks, CVE probes, and more! 

```
./httpx -l targets.txt -sc -cl -td -j -o targets-httpx-1.json
./httpx -l targets.txt -sc -cl -td -tls-grab -j -o targets-httpx-tls-grab-1.json
```

```
nmap -p 80 -T4 -sC -sV --script=http-enum -vv 10.0.0.1
nmap -p 80 -T4 -sC -sV --script="vuln" -vv 10.0.0.1
```

```
nikto -h http://10.0.0.1
```

```
nuclei -target 10.0.0.1 -t http
```

## Identify web stack
  *  Collect data on underlying web technology
  *  Identify hosting provider vs self-hosted IP spaces
      *  Performing passive recon for DNS and whois data
  *  Identify underlying operating systems
      *  Self-hosted OS may be identified via `nmap` TCP/IP fingerprinting
      *  Cloud-hosted OS may be identified via documentation or application behavior/messages
  *  Identify DBMS, connectors, [ORMs](https://www.geeksforgeeks.org/dbms/what-is-object-relational-mapping-orm-in-dbms/), etc.
      *  Information disclosures such as verbose error output may make this obvious
      *  Potential DBMS/RDS solutions may be suggested by cloud provider documentation 
  *  Identify backend languages, frameworks, and routing
      *  HTTP headers often expose some level of backend server information
  *  Identify dependencies or other components of the application
      *  Monitor for interesting HTTP headers
      *  Extracting metadata of generated content can expose dependencies

## Source code review
  *  **VIEW THE SOURCE LUKE**
      *  Watch out for anything that resembles an HTTP resource
      *  Read all comments, and watch for web stack related info
  *  Consider creating a personal sitemap to track reviewed pages
  *  Don't mangle code when using online deobfuscators/beautifiers

## Content discovery
  *  Common sitemaps include `robots.txt` and `sitemap.xml`
      *  Research sitemap locations of any underlying CMS/frameworks
  *  `katana` for crawling/spidering web apps
      *  Includes options for crawling via JS/DOM parsing (`jsluice` can be memory intense)
      *  Form extraction aids identification of hidden form inputs
      *  Regex filter endpoints which destroy sessions for authenticated crawling
  *  `dirsearch`/`ffuf` for fuzzing for files, directories, API actions/endpoints, routes, etc.
      *  Monitor network conditions and adjust scan timings accordingly
      *  Use smaller wordlists with expected file extensions for quick hits within the web root
      *  Perform recursive directory scanning while with incrementing wordlist size
  *  Combine relevant lists and remove duplicates entries
      *  Various `seclists` [files for HTTP directory/file discovery](https://github.com/danielmiessler/SecLists/tree/master/Discovery/Web-Content)
      *  Consider scraping targets for words of interest

// Unauthenticated crawling from index page
```
katana -u 'http://10.0.0.1' -jc -jsl -kf all -fx -td -pc -kb-endpoints -headless -fs fqdn -ndef -j -o katana.json
jq '.request.endpoint' katana.json
```

// Authenticated crawling from index page
```
katana -u 'http://10.0.0.1' -H 'Cookie: session=00000000000000000000000000000000' -jc -jsl -kf all -fx -td -pc -kb-endpoints -headless -fs fqdn -cos '^.*logout$' -ndef -j -o katana.json
jq '. | select(.response.forms != null) | {endpoint: .request.endpoint, forms: .response.forms}' katana.json
```

// Various wordlist paths and sorting by size 
```
ls -la --sort=size /usr/share/seclists/Discovery/Web-Content
/usr/share/wordlists/dirbuster/*
/usr/share/seclists/Discovery/Web-Content/*
/usr/share/dirb/*
```

// Fuzzing a web root for quick hits using smaller lists
```
dirsearch -u 'http://10.0.0.1' -w /usr/share/wordlists/dirb/common.txt -e 'php,phar,inc,php.bak,php~' -f -t 10 --full-url --format json -o dirsearch.json
jq --arg size content-length '.results.[] | {url: .url, size: .[$size]}' dirsearch.json
```

// Recursively fuzzing a web root for directory structures
```
dirsearch -u 'http://10.0.0.1' -w /usr/share/wordlists/seclists/Discovery/Web-Content/raft-small-directories-lowercase.txt -r -R 5 -t 10 --full-url -O json -o dirsearch.json
jq --arg size content-length '.results.[] | {url: .url, size: .[$size]}' dirsearch.json
```

// Fuzzing for API actions/endpoints using a [`heredoc`](https://en.wikipedia.org/wiki/Here_document) combination of wordlists
```
ffuf -w <(cat /usr/share/seclists/Discovery/Web-Content/api/*.txt | sort -u):ACTION -u 'http://10.0.0.1/api/ACTION'
```

## VHOST busting
  *  `gobuster` for bruteforcing [Virtual Hosts](https://httpd.apache.org/docs/current/vhosts/)
  *  Various `seclists` [files for VHOST discovery](https://github.com/danielmiessler/SecLists/tree/master/Discovery/DNS)
      *  Combine desired lists to remove duplicates entries
      *  Start with smaller groups of lists to check for quick hits
      *  Modify wordlists based on any known naming conventions

```
gobuster vhost --url http://example.com --wordlist /usr/share/seclists/Discovery/DNS/namelist.txt -t 40 --append-domain
```

```
/usr/share/seclists/Discovery/DNS/*
```

## Parameter fuzzing
  *  `wfuzz` for fuzzing parameters of an HTTP resource
      *  Also applies to REST APIs
      *  Parameters often exist without being listed in the HTML source
  *  Fuzz parameter values as well
      *  Consider creating a smaller wordlist to avoid massive request amounts
      *  Use alphanum characters, web attack strings, commands, anything!
      *  Fuzz multiple times using different HTTP methods
  *  Various `seclists` [files for fuzzing parameters](https://github.com/danielmiessler/SecLists/tree/master/Fuzzing)
      *  Select any lists related to the web stack in-use
      *  Includes wordlists for fuzzing various web attacks
      *  Consider using a directory list as well

```
wfuzz -w /path/to/wordlist.txt http://10.0.0.1/page?FUZZ=id
wfuzz -w /path/to/wordlist1.txt -w /path/to/wordlist2.txt http://10.0.0.1/page?FUZZ=FUZ2Z
```

```
/usr/share/seclists/Discovery/Web-Content/burp-parameter-names.txt
/usr/share/seclists/Discovery/Web-Content/api/*
/usr/share/seclists/Fuzzing/command-injection-commix.txt
/usr/share/seclists/Fuzzing/LFI/*
/usr/share/seclists/Fuzzing/SQLi/*
/usr/share/seclists/Fuzzing/XSS/*
```

## [WebDAV](http://www.webdav.org/)
  *  Upload/download files from a shared portion of the filesystem
  *  `davtest` useful for quickly testing a bunch of filetypes
  *  `cadaver` useful for manually interacting with WebDAV shared files

```
davtest -url 'http://10.0.0.1/'
davtest -auth bob:password -url 'http://10.0.0.1/'
cadaver http://10.0.0.1
```

## CMS detection
  *  HTTP response headers can potentially disclose CMS
      *  CMS can appear in source code but may not disclose version number
      *  CMS directories may appear disallowed in **robots.txt**
  *  Once a CMS is identified check default/install/config files for version numbers

## [Wordpress](https://wordpress.com/) enumeration
  *  `wpscan` will withhold vulnerability info if you do not supply an API key
      *  `searchsploit` **everything**
      *  Do both passive and aggressive plugin detection
      *  It can also enumerate users!
  *  There are a variety of methods to achieve RCE using wordpress admin creds: **GTS**

```
wpscan --url http://example.com
wpscan --url http://example.com --plugins-detection aggressive
wpscan --url http://example.com -e u1-10000
wpscan --url http://example.com --enumerate ap,at,cb,dbe
```

## [Coldfusion](https://www.adobe.com/products/coldfusion-family.html) [enumeration](https://nets.ec/Coldfusion_hacking)
  *  `nmap` has [NSE scripts for CF vuln scanning](https://nmap.org/search/?q=coldfusion)
  *  Version number should be obvious if login panels are available
      *  `searchsploit` all the things

## [Drupal](https://www.drupal.org/) enumeration
  *  Drupal version often exposed via website source code
  *  `droopescan` useful for quick enumeration of drupal
      *  No longer maintained, easiest to run with `docker`
  *  NSE has some scripts for drupal enum
  *  `searchsploit` and probably check `drupalgeddon`

```
nmap -p 80 --script="*drupal*" 10.0.0.1
```

// Docker build and usage
```
git clone https://github.com/droope/droopescan.git && cd droopescan
sudo docker build -t droope/droopescan .
sudo docker run --rm droope/droopescan scan drupal -u http://10.0.0.1/
```

// Docker image/container cleanup
```
sudo docker rm $(sudo docker ps -aq)
sudo docker rmi $(sudo docker images -a -q)
```
