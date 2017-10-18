Thanks.  Here's how the money you give will be spent:

 * 100% - VPS nodes (which is the type of computer server we need) through whoever is currently the cheapest provider<sup>1</sup>

![Chart](http://i.imgur.com/oyuO9kZ.png)

<hr>
<sup>1</sup> The provider **must** support [Net Neutrality](https://en.wikipedia.org/wiki/Net_neutrality), an [Open Internet](https://www.fcc.gov/openinternet), and preferably be a member of the [EFF](https://www.eff.org/), [FSF](http://www.fsf.org/), and/or [GNU](https://www.gnu.org/home.en.html).

## Balance
<table>
<tr><td>Month</td><td>Cost</td><td>Revenue</td><td>Net</td></tr>
<tr><td>June 2015</td><td>$60.00</td><td>$0</td><td style='color:red'>-$60.00</td></tr>
<tr><td>July 2015</td><td>$23.89</td><td>$0</td><td style='color:red'>-$23.89</td></tr>
<tr><td>August 2015</td><td>$29.85</td><td>$0</td><td style='color:red'>-$29.85</td></tr>
<tr><td>Sept 2015</td><td>$28.85</td><td>$0</td><td style='color:red'>-$28.85</td></tr>
<tr><td>Oct 2015</td><td>$38.85</td><td>$0</td><td style='color:red'>-$38.85</td></tr>
<tr><td>Nov 2015</td><td>$38.85</td><td>$0</td><td style='color:red'>-$38.85</td></tr>
<tr><td>Dec 2015</td><td>$38.85</td><td>$0</td><td style='color:red'>-$38.85</td></tr>
<tr><td>Jan 2016</td><td>$38.33</td><td>$0</td><td style='color:red'>-$38.33</td></tr>
<tr><td>Feb 2016</td><td>$28.42</td><td>$0</td><td style='color:red'>-$28.42</td></tr>
<tr><td>Mar 2016</td><td>$27.92</td><td>$0</td><td style='color:red'>-$27.92</td></tr>
<tr><td>Apr 2016</td><td>$28.77</td><td>$0</td><td style='color:red'>-$28.77</td></tr>
<tr><td>Balance</td><td>$382.58</td><td>$0</td><td style='color:red'>-$382.58</td></tr>
</table>

### Financial Status
Initially when I started indycast in June 2015, I was mostly living off savings.  I got a fulltime job around October 2015 after a 3-year hiatus so I can bankroll this thing for a while.  Help would be nice though

### Cost reduction status
The entire Minokawa and Nargun release cycles (covering about 4 months) were dedicated to making indycast smaller and less resource intensive. It was moved from Python 2->3 and went from multi-process to multi-thread.  The current (as of this writing) Obariyon version, started March 7, 2016 does twice-an hour monitoring of network load, system load, disk usage, memory usage, network latency, open file count, thread count, and network connection count in a hope to flatline and greatly reduce all of them.  The next step in May 2016 was to consolidate the servers on to fewer machines. 

As of 2017 there's still a model that could make it work better. Multi-station servers (that is not having single self-contained station instances) would likely further reduce the overhead. Each station roughly sits at about 65 +/- 10MB of memory and at least some of that is the python world and the libraries overhead.

For more information on these numbers see [the current network with maintainers and cost](https://github.com/kristopolous/DRR/wiki/Current-Architecture)

## Donating through PayPal

 1. Use the donate button on [the website](http://indycast.net/#donate) or just deposit it into kristopolous@yahoo.com.
 1. I'll update the list of donators, dates, and amounts on this page.
 1. I'll deduct that amount from the recurring costs.

Thanks for helping

## Is it tax-deductible?

No. Hiring a lawyer for that paperwork is about $300.  We have to file articles of incorporation, go to court, etc ... running the servers is more important than spending the money on that.  If you want to either pay for the legal effort or if you are a lawyer that does this and wants to do it for us, then please [send an email](mailto:indycast@googlegroups.com) to [the mailing list](https://groups.google.com/d/forum/indycast).

## Past donations

(attractive dust)