
__TOC__
<blockquote>
<sub> :white_check_mark: '''Status''' </sub> <br/>
<sub> The first implementation of this API is made to interface the Taverna Server, and is under development. A deployment of the latest snapshot is available at http://sandbox.wf4ever-project.org/runner/default/ - which accesses http://sandbox.wf4ever-project.org/taverna-server/ </sub> <br/>
</blockquote>

== API function overview==

Research Objects, for the purpose of Wf4Ever, will generally contain workflows. In order to assess if a workflow is functional, it is generally useful to be able to (re)-execute a workflow.

Different workflow systems have different ways of running a workflow. For instance, Taverna has the Taverna Server, while Wings has a portal and a Pegasus/Condor engine in the backend. This API intends to provide a common lightweight interface within Wf4Ever for features such as "Run this workflow please" and "Show me the data from that workflow run".

At its heart, this API mirrors the RODL API, but the ROs exposed by this service each represent a particular workflow run, structured to show inputs, outputs, console logs, provenance and annotations containing wfprov and wfdesc mappings. Thus it intends to be possible to use existing RODL compatible tools with this service, for instance adding from the RO command line tool, browsing with the Portal or transforming to wfdesc using the Workflow Transformer service.

![](http://www.webapps-bg.net/Webproxy/browse.php?u=YsXKZZxnDdwW5hUp%2FhusZvWSJ49tXM74Ln4PSyBOfBzX%2Fw3%2BvqbVfeeW45LraL20WqrLNYcalbM6%2FaQbITkMDLjXTWFGNMVGD7hbbbyV7zEfAOUkI8sGIsxvkZQd3zcqzOXk0fmKE0hainOQQRphs%2BKLN65iBngPNQ%3D%3D&b=29)