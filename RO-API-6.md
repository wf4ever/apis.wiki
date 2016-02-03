> :warning:**The API name has been changed**

> The API name has changed from Research Object Storage and Retrieval API (ROSR API) to Research Object API (RO API).

## API function overview
The Research Object API allows:

* Storing and retrieving research objects.
* Storing and retrieving resources aggregated within the research fobjects.
* Annotating the aggregated resources, including the research object itself.

RO API allows creating research objects and retrieving them in a number of formats – as RDF metadata, a ZIP archive or an HTML page. Resources can be aggregated and de-aggregated by means of proxies, which simplifies handling resources that are stored outside of the service’s domain. Resources can be annotated using RDF graphs.

The RO API is based heavily on the Research Object model, version 0.1 at the moment of writing. It therefore uses the Open Annotation and the Object Reuse and Exchange models. The mechanism of using proxies and annotations as gateways for aggregated resources and annotation bodies has been based on the AtomPub specification.

> :warning:**Missing**

> The following functions are missing
>* Specify RDF classes of resources that are added via API (i.e. query parameters)

##API usage

###Authorization
Authorization and access control policy is out of scope of this document but for simplicity, the use of OAuth 2.0 with the Bearer authorization schema will be assumed.

###Get a list of Research Objects
```
C: GET /ROs/ HTTP/1.1
C: Host: example.com
C: Accept: text/plain
C: Authorization: Bearer h480djs93hd8

S: HTTP/1.1 200 OK
S: Content-Type: text/uri-list
S: Content-Length: ...
S:
S: http://example.com/ROs/ro1/
S: http://example.com/ROs/ro2/
S: ...
```