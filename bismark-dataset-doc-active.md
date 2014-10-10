# BISmark Dataset - Active Measurements - Oct2014

Active measurements are a set of automated commands periodically executed by BISmark routers to generate network performance statistics, currently, for the following type of measurements:
* Download Throughput
* Upload Throughput
* Round Trip Latency
* Last Mile Latency
* Shape Rate
* Under Load
* Show All

Standard linux commands such as **ping**, **fping**, **paris-traceroute**, **netperf**, **ditg** and **shaperprobe** generate compressed xml data available for free download in our [dataset repository](http://uploads.projectbismark.net).
The dataset feeds the [BISMark Network Dashboard](http://www.networkdashboard.org/) displaying histograms per device, ISP, or country. Most of the measurements are taken against the MLab servers. A typical day of BISmark active measurements will run approximately the following number of xml lines per tool:

> 378 DITG,
> 2341 FPING,
> 448 HOST,
> 1150 paristraceroute,
> 28 NETPERF,
> 313 PING

## XML Format

Each XML file accumulates multiple measurements as shown below. The main xml tag `<measurements ..>` opens the set of tags with test results for each tool and parameter `<measurement param="..." tool="..."`. The `version="1.3"` is used for our parser server to enable the appropriated parser version for handling the data contained in the file. Syntactical xml errors only invalidate the lines where they are found, not the entire XML document.

**Header:** <br>
`<?xml version="3.0" encoding="UTF-8" standalone="yes"?>` <br>
`<measurements version="1.3">` <br>
      &nbsp; &nbsp; `<info deviceid="OWA81AXXXXXXXX" />` 

**Content:** <br>

`<measurement param="LMRTT" tool="PING" srcip="XX.XX.XX.XX" dstip="XX.XX.XX.XX" timestamp="1409703495" avg="7.286200" std="2.578413" min="4.073000" max="11.356000" med="7.996500" iqr="4.247000"  />` <br>
`<measurement param="BITRATE" tool="NETPERF_1" srcip="XX.XX.XX.XX" dstip="XX.XX.XX.XX" timestamp="1409703533" avg="13565.300000" std="0" min="13565.300000" max="13565.300000" med="13565.300000" iqr="0" direction="dw" /> ` <br>
**...** <br>

**Footer:** <br>
`</measurements> `

In order to have any new tool data being automatically parsed by our servers, this template has to be adopted. 
Otherwise, the data will be ignored. <br>
param - tool parameter; <br>
tool(id) - linux tool in use; <br>
srcip - source ipv4 address; <br>
dstip - destination ipv4 address; <br>
timestamp - epoch format timestamp; <br>
avg/max/min/std/iqr - average/maximum/minimum/standard deviation/inter quartile range readings; <br>
direction - download or upload directions;


### Download Throughput

![](https://github.com/projectbismark/projectbismark) <br>
Figure 1. Download Throughput <br>

Download Throughput is the rate at which content is transferred from the Internet to your home, and is what most people mean when they talk about the "speed" of Internet access. BISmark performs two slightly different measurements to measure download throughput: 

Single-threaded TCP is the performance of a single data transfer, and approximates the performance you would normally observe from your Internet service (e.g. when downloading a single file).

Multi-threaded TCP is the performance of several simultaneous data transfers, and approaches the maximum performance you can hope to observe from your Internet service (e.g. aggregate speed when downloading multiple files simultaneously).
A small difference is expected between the two numbers. If the difference is large, something may be wrong with your connection or our measurement server, or you may be very far away from our nearest measurement server.

![](https://github.com/projectbismark/projectbismark) <br>
Figure 1. Download Throughput view<br>

`<?xml version="3.0" encoding="UTF-8" standalone="yes"?>`

`<measurements version="1.3">`
        `<info deviceid="OWF81A67CA8A00" />`

`</measurements>`

### Upload Throughput

![](https://github.com/projectbismark/projectbismark) <br>
Figure 2. Upload Throughput view<br>

Upload Throughput is the rate at which content is transferred from your home to the Internet. While upload throughput is often less than download throughput for most types of residential Internet service, it is still important for users who frequently upload large photos, videos, or work documents. BISmark performs two slightly different measurements to measure upload throughput:

Single-threaded TCP is the performance of a single data transfer, and approximates the performance you would normally observe from your Internet service (e.g. when uploading a single file).
Multi-threaded TCP is the performance of several simultaneous data transfers, and approaches the maximum performance you can hope to observe from your Internet service (e.g. aggregate speed when uploading multiple files simultaneously).
A small difference is expected between the two numbers. If the difference is large, something may be wrong with your connection or our measurement server, or you may be very far away from our nearest measurement server.

### Round Trip Latency

![](https://github.com/projectbismark/projectbismark) <br>
Figure 3. Round Trip Latency view<br>

Round Trip Latency is the amount of time it takes for a message from your home to reach a particular server on the Internet and then return to your home. In general, lower latency is better, and low latency is especially important for Internet telephone (VoIP) and video calls, gaming, and video streaming. High latency also affects the performance of most web traffic. 

Latency increases with geographical distance, which means that latencies between points across the United States or between Europe and the U.S. are expected to be high (more than 100 milliseconds). If no server in the plot below has a round trip latency of less than 50 milliseconds, it may mean that you are far away from the nearest measurement server, or that your Internet connection has high latency. To verify if it is your Internet connection, look at Last mile latency too.

### Last Mile Latency

![](https://github.com/projectbismark/projectbismark) <br>
Figure 4. Last Mile Latency view <br>

Last Mile Latency is the amount of time it takes for a message from your home to reach your Internet service provider's (ISP's) network and then return to your home. As this delay is usually introduced by the length of cable and other equipment between your home and your ISP, it is often called the last mile latency. 

As with round trip latency, high last mile latency negatively affects the performance of many common Internet applications. Last mile latency is particularly important because all traffic that travels between your home and the Internet experiences at least this much delay.

### Shape Rate

Shape rate measurements or rate limit detection are taken by the ShapeProbe tool. It actively generates general UDP data in order to detect traffic degradation by ISPs. For both upload and download ShapeProbe shows the expected internet link capacity and the estimated link degradation in Mbits/sec.


![](https://github.com/projectbismark/projectbismark) <br>
Figure 5. Shape Rate view<br>

