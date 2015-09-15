```
➜  pycepa git:(master) ./tor.py start
2015-09-15 03:41:03,863:core.daemon: starting server..
2015-09-15 03:41:03,874:modules.Tor: initializing Tor.
2015-09-15 03:41:04,093:modules.Test: requesting http://google.com/
2015-09-15 03:41:04,095:modules.Tor.TorConnection: initiating connection to guard node SoulOfTheInternet: 109.239.48.152:6666.
2015-09-15 03:41:04,099:core.daemon: server successfully started.
2015-09-15 03:41:04,707:modules.Tor.TorConnection: connection to guard node established.
2015-09-15 03:41:04,924:modules.Tor.TorConnection: OR SoulOfTheInternet: got versions
2015-09-15 03:41:04,929:modules.Tor.cell.cell: got cert type 1, hash: <Certificate(subject=<Name([<NameAttribute(oid=<ObjectIdentifier(oid=2.5.4.3, name=commonName)>, value=u'www.pfh5essor.net')>])>, ...)>
2015-09-15 03:41:04,930:modules.Tor.cell.cell: got cert type 2, hash: <Certificate(subject=<Name([<NameAttribute(oid=<ObjectIdentifier(oid=2.5.4.3, name=commonName)>, value=u'www.45iazbnplbawo5qs.com')>])>, ...)>
2015-09-15 03:41:04,930:modules.Tor.TorConnection: OR SoulOfTheInternet: got certs
2015-09-15 03:41:04,930:modules.Tor.TorConnection: OR SoulOfTheInternet: got authchallenge
2015-09-15 03:41:04,931:modules.Tor.TorConnection: OR SoulOfTheInternet: got netinfo
2015-09-15 03:41:04,935:modules.Tor.Circuit: initializing circuit id 3632251687
2015-09-15 03:41:04,935:modules.Tor.Circuit: extending circuit id 3632251687 to SoulOfTheInternet.
2015-09-15 03:41:04,937:modules.Tor.Circuit: adding somerandomrelay to circuit 3632251687 wait list.
2015-09-15 03:41:04,937:modules.Tor.Circuit: adding aurora to circuit 3632251687 wait list.
2015-09-15 03:41:05,158:modules.Tor.Circuit: completed handshake with SoulOfTheInternet in circuit id 3632251687.
2015-09-15 03:41:05,158:modules.Tor.Circuit: extending circuit id 3632251687 to somerandomrelay.
2015-09-15 03:41:05,410:modules.Tor.Circuit: completed handshake with somerandomrelay in circuit id 3632251687.
2015-09-15 03:41:05,410:modules.Tor.Circuit: extending circuit id 3632251687 to aurora.
2015-09-15 03:41:05,705:modules.Tor.Circuit: completed handshake with aurora in circuit id 3632251687.
2015-09-15 03:41:05,705:modules.Tor.Circuit: established circuit id 3632251687.
2015-09-15 03:41:05,710:modules.Tor.TorStream: stream 53621: opening tcp stream to: 74.125.136.101:80
2015-09-15 03:41:06,103:modules.Tor.TorStream: stream 53621: got relay connected cell
2015-09-15 03:41:06,617:modules.Test: got chunk http://google.com/: <HTML><HEAD><meta http-equiv="content-type" content="text/html;charset=utf-8">
<TITLE>301 Moved</TITLE></HEAD><BODY>
<H1>301 Moved</H1>
The document has moved
<A HREF="http://www.google.com/">here</A>.
</BODY></HTML>

2015-09-15 03:41:06,617:modules.HTTPClient: all bytes read, closing connection.
2015-09-15 03:41:06,619:modules.Test: http get to http://google.com/ request completed.
2015-09-15 03:41:06,619:modules.Test: requesting http://directory/
2015-09-15 03:41:06,633:modules.Tor.TorStream: stream 39633: opening directory stream
2015-09-15 03:41:06,947:modules.Tor.TorStream: stream 39633: got relay connected cell
2015-09-15 03:41:07,347:modules.Test: got chunk http://directory/: <?xml version="1.0"?>

<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Strict//EN"

    "http://www.w3.org/TR/xhtml1/DTD/xhtml1-strict.dtd">

<html xmlns="http://www.w3.org/1999/xhtml">

<head>

<meta http-equiv="Content-Type" content="text/html;charset=utf-8" />

<title>This is a Tor Exit Router</title>
<style type="text/css">
#logo {
	box-shadow: 0px 0px 0px 7px #dcdcdc;
}
</style>

</head>

<body>
<center>
	<img src="http://enn.lu/img/FVDE_Logo_LQ.png" alt="FVDE" height="200" width="180" id="logo"/>
</center>
<p style="text-align:center; font-size:xx-large; font-weight:bold">Frënn vun der Ënn</p>
The "Frënn vun der Ënn" is a non-profit organization fighting for human and citizen rights. We are based in Luxembourg, Europe. We are a bunch of hackers who are constantly changing th
2015-09-15 03:41:07,366:modules.Test: got chunk http://directory/: e environment around us and focusing now on upholding the so beloved anonymity on the net.</p>
<p style="text-align:center; font-size:16 px; font-weight:bold">Abuse handling</p>
Please send any complaints to <a href="mailto:abuse@enn.lu">abuse {AT} enn {DOT} lu</a> <br />
Please notice that any abuse not originating from the servers physical location country <b>will be trashed</b>!<br />
For more information, have a look at <a href="http://enn.lu">enn.lu</a>
<p style="text-align:center; font-s
2015-09-15 03:41:07,368:modules.Test: got chunk http://directory/: ize:16 px; font-weight:bold">This is a Tor Exit Node</p>



<p>
Most likely you are accessing this website because you had some issue with
the traffic coming from this IP. This router is part of the <a
href="https://www.torproject.org/">Tor Anonymity Network</a>, which is
dedicated to <a href="https://www.torproject.org/about/overview">providing
privacy</a> to people who need it most: average computer users. This
router IP should be generating no other traffic, unless it has been
compromised.<
2015-09-15 03:41:07,371:modules.Test: got chunk http://directory/: /p>





<!-- FIXME: you should probably grab your own copy of how_tor_works_thumb.png

     and serve it locally -->



<p style="text-align:center">

<a href="https://www.torproject.org/about/overview">

<img src="https://www.torproject.org/images/how_tor_works_thumb.png" alt="How Tor works" style="border-style:none"/>

</a></p>



<p>
Tor sees use by <a href="https://www.torproject.org/about/torusers">many
important segments of the population</a>, including whistle blowers,
journalists, Chi
2015-09-15 03:41:07,374:modules.Test: got chunk http://directory/: nese dissidents skirting the Great Firewall and oppressive
censorship, abuse victims, stalker targets, the US military, and law
enforcement, just to name a few.  While Tor is not designed for malicious
computer users, it is true that they can use the network for malicious ends.
In reality however, the actual amount of <a href="https://www.torproject.org/docs/faq-abuse">abuse</a> is quite low. This
is largely because criminals and hackers have significantly better access to
privacy and anonymit
2015-09-15 03:41:07,376:modules.Test: got chunk http://directory/: y than do the regular users whom they prey upon. Criminals
can and do <a href="http://voices.washingtonpost.com/securityfix/2008/08/web_fraud_20_tools.html">build,
sell, and trade</a> far larger and <a href="http://voices.washingtonpost.com/securityfix/2008/08/web_fraud_20_distributing_your.html">more
powerful networks</a> than Tor on a daily basis. Thus, in the mind of this
operator, the social need for easily accessible censorship-resistant private,
anonymous communication trumps the risk of
2015-09-15 03:41:07,378:modules.Test: got chunk http://directory/:  unskilled bad actors, who are
almost always more easily uncovered by traditional police work than by
extensive monitoring and surveillance anyway.</p>



<p>
In terms of applicable law, the best way to understand Tor is to consider it a
network of routers operating as common carriers, much like the Internet
backbone. However, unlike the Internet backbone routers, Tor routers
explicitly do not contain identifiable routing information about the source of
a packet, and no single Tor node can det
2015-09-15 03:41:07,381:modules.Test: got chunk http://directory/: ermine both the origin and destination
of a given transmission.</p>



<p>
As such, there is little the operator of this router can do to help you track
the connection further. This router maintains no logs of any of the Tor
traffic, so there is little that can be done to trace either legitimate or
illegitimate traffic (or to filter one from the other).  Attempts to
seize this router will accomplish nothing.</p>
</body>

</html>




2015-09-15 03:41:07,381:modules.HTTPClient: all bytes read, closing connection.
2015-09-15 03:41:07,382:modules.Test: http get to http://directory/ request completed.
2015-09-15 03:41:07,384:modules.Tor.TorStream: stream 39633: got relay end cell
```