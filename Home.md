Cloudviewer Overview Page

1. What is Cloudviewer?

Cloudviewer is a scriptcollection for monitoring VMWare base Clusters,Hosts,Datastores and VMs with Nagios (OMD).
Cloudviewer depends on the 5.5 Version of the VMWare Perl SDK.
It is working with one active check per vCenter which pulls the data from the vcenter and putting it into passiv checks after inspecting it.

Possible checks you can use for your objects are: 
You can also build dynamic checks for performance data and for external checks like check_http.

The Nagiosinventory is created automatically by the second cloudviewer script which runs as a cronjob and queries all vCenter Objects periodically and configures the nagios objects for it.

The following picture gives you an overview of how cloudviewer is working:

![](http://www.stock-alexander.de/cloudviewer/cloudviewer.jpeg)
