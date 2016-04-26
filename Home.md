Made a one-character change to the js file, changing http:// to https://

When running a secure site, to avoid browser warnings and/or errors when scripts are coming from different sites, I've found it necessary to change some of the protocols to https, which requires editing the config files, the script calls, etc. For example, in the xmpcfg.js file, changing HTTP to HTTPS seems to do the trick.

As a general comment, should XMPie be using protocol-less relative links? By omitting the HTTP or HTTPS entirely? The general HTML rule is that when a URL’s protocol is omitted, the browser uses the underlying document’s protocol instead. "Protocol-less" URLs allow references like this to work:
```javascript
//ajax.googleapis.com/ajax/libs/jquery/1.4.4/jquery.min.js
```
Is this a good way to reference third party content that’s available via both HTTP and HTTPS?
That way nobody would have to poke at the code to make things work in secure environments.
I'm just not sure how well protocol-less links work within the Angular framework/XMPie framework.